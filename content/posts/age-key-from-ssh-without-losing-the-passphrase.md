---
title: "Age Key from SSH without Losing the Passphrase"
date: 2026-12-17T22:17:39+01:00
---

Recently Michael Stapelberg updated his blog post about [Secret Management with
sops-nix] with regard to post-quantum (PQ) age keys and changed something
essential in the process. He stopped deriving his age keys from his SSH keys.

While he has good reasons not to do so (see below), I think you can still keep
some of the comforts of [ssh-to-age] while retaining the security of a
passphrase, if you are willing to stick with ed25519 (for now).

This applies not just to NixOS/sops-nix but to SOPS with SSH-derived keys in
general.

P.S. (Pre Scriptum?): While basically being done with the text, I found the
easier `SOPS_AGE_SSH_PRIVATE_KEY_FILE` and added [another
section](#ignoring-ssh-to-age-and-using-sops-directly) at the end.

## Two Plus One Reasons Not to Derive Age Keys from SSH Keys

First, saving the age key from [ssh-to-age] creates a [copy without a
passphrase]. You cannot directly use the age key to authenticate via SSH, but
with a [custom ssh-agent] it _can_ be used _for_ SSH authentication. I think
this is no issue for the target NixOS host keys. The host keys are not
passphrase-protected, and both keys should have the same owner (`root`), group
(`root`), and mode (`0600`), thus not increasing the attack surface
(significantly).

Secondly, [ssh-to-age] does not allow for deriving PQ keys — (oh no, an em-dash)
and that was the main point of the blog update to migrate to PQ.

Both age and SSH have their own type of PQ hybrid keys. Their classical halves
both use Curve25519, but their post-quantum algorithms differ: age uses ML-KEM
(FIPS 203) for its _encryption_, SSH uses ML-DSA (FIPS 204) for _signing_
(authentication). I understand that both use a module-lattice-based (the "ML")
approach, but I don't know if that translates in any way from one algorithm to
the other like it does from ed25519 (signing) to X25519 (encryption), which is
what [ssh-to-age is based on][Using Ed25519 signing keys for encryption].

My current guess is that ML-DSA and ML-KEM are different enough that they cannot
be converted into one another. I am no cryptographer, though, and I would also
not be surprised if it is possible.

> Note from the sands (LLM): "ML-KEM and ML-DSA compute modulo different primes
> (3329 vs. 8380417), and an ML-DSA public key drops the low bits of its vector
> (it only stores t1). There is nothing left to convert into an ML-KEM key."

~~Computer~~ Sand say no.

Another reason not mentioned by Michael: using the same key for both signing and
encryption might not be best practice. For example, what if something
weakens/cracks the signing algorithm (or implementation)? Now you have also
compromised your encryption key. Or vice versa.

## Can I Not Store the Age Key?

For now, the solution to have PQ and eat it, too, is to have two unrelated keys.
Not as elegant, but very manageable.

If you are fine with no PQ keys (for now) but want to keep the key
passphrase-protected, there is another way.

```bash
# starting from a fresh sops directory for a demo
cd "$(mktemp -d)"

# create an SSH key
ssh-keygen -t ed25519 -N test -C "test" -f ./id_ed25519.test

# use derived age key as default encryption recipient
cat <<EOF > .sops.yaml
creation_rules:
  - age: $(ssh-to-age -i ./id_ed25519.test.pub)
EOF

# create an example file
sops edit example.yaml
```

This creates a file you can no longer read or edit because it got encrypted
for the public age key we do not have a private age key for yet. The "regular"
way would now be to generate the age key.

```bash
# create key (it will be usable without passphrase)
echo test | ssh-to-age -private-key -stdinpass -i ./id_ed25519.test -o key.txt

# Edit file again
SOPS_AGE_KEY_FILE=./key.txt sops edit example.yaml
# SOPS_AGE_KEY_FILE because the key is not at ~/.config/sops/age/keys.txt
```

Instead of `SOPS_AGE_KEY_FILE` we use `SOPS_AGE_KEY_CMD` and write a little
script to prompt for our passphrase. We cannot simply use `read`, as sops does
not connect our terminal to the command's stdin. We could work around this
limitation by writing the prompt to and reading the passphrase from `/dev/tty`,
but I believe `pinentry` (`pinentry-gtk` in my case) is the better tool for the
job here. Another way could be to use `systemd-ask-password`, but that would
require a `systemd-tty-ask-password-agent --query` call in another terminal.

We call it `ssh-to-age.sh` and make it executable (`chmod +x ./ssh-to-age.sh`).
While the first few lines configure pinentry, the `sed` takes the data line
(starting with `D`) and only prints the entered passphrase.

```bash
#!/usr/bin/env bash
{
    echo 'OPTION ttyname=/dev/tty'
    echo 'SETPROMPT SSH key passphrase:'
    echo 'SETDESC Unlock the SSH key for SOPS'
    echo 'GETPIN'
    echo 'BYE'
} |
    pinentry-gtk |
    sed -n 's/^D //p' |
    ssh-to-age -private-key -stdinpass -i ./id_ed25519.test
```

Putting it together, we edit the file again.

```bash
SOPS_AGE_KEY_CMD='./ssh-to-age.sh' sops edit example.yaml
```

This should bring up the pinentry dialog to type in the passphrase `test` and
open the file.

A downside that cannot be prevented is that you cannot use your SSH agent for
doing this, since the agent does the signing itself and does not reveal the
private key.

## Putting It into Permanent Use

If you wanted to build something like this on a permanent basis, you could
export `SOPS_AGE_KEY_CMD=~/.config/sops/ssh-to-age.sh` (or wherever you like to
keep custom scripts) and replace the key path with the path to your proper SSH
key. Keep in mind that at the time of writing, this only works for ed25519 keys,
and your script should probably handle errors better than just getting the data
line. 😉 (For example, my LLM review flagged that the escapes from pinentry's
Assuan protocol are not handled properly, e.g. passphrases with `%` would fail.)

## Ignoring ssh-to-age and Using SOPS Directly

sops 3.10.0 added "SSH support for age", which basically means instead of
`- age: age1…` you do `- age: ssh-ed25519 AAAA…` and
`SOPS_AGE_SSH_PRIVATE_KEY_FILE`. This _does not_ result in the same age keypair
as ssh-to-age would generate! This means you need to update the recipients in
`.sops.yaml` and run `sops updatekeys` on your files. This does, however, work
properly with passphrase-protected keys, but it still does not use the SSH agent
(because that is not possible).

If you don't want to do this, you can still use a script like the owe above to
keep compatibility, but keep in mind its limitations.

[Secret Management with sops-nix]: https://michael.stapelberg.ch/posts/2025-08-24-secret-management-with-sops-nix/
[ssh-to-age]: https://github.com/Mic92/ssh-to-age
[copy without a passphrase]: https://github.com/Mic92/ssh-to-age/commit/983891e2f93209f51091d19ac9a512b2890269da
[custom ssh-agent]: https://github.com/Mic92/ssh-to-age/issues/252
[Using Ed25519 signing keys for encryption]: https://words.filippo.io/using-ed25519-keys-for-encryption/
