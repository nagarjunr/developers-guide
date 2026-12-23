# SSH Key Hygiene and Safe Rotation

How to create, deploy, restrict, rotate and store SSH keys across a handful of machines
(laptop, home servers, cloud VMs, automation agents) without locking yourself out and
without leaving secrets scattered around. The rotation procedure here was exercised
end to end on a real set of machines, including a negative test that proves the old key
is dead.

> Placeholders: `<client>` is the machine that logs in, `<server>` is the machine being
> logged into, `<user>` is the account on the server, `<name>` is a key file name.

## Contents

1. [The one rule](#the-one-rule)
2. [Choosing a key type per use](#choosing-a-key-type-per-use)
3. [Generate on the client that will use it](#generate-on-the-client-that-will-use-it)
4. [Allow one machine to SSH into another](#allow-one-machine-to-ssh-into-another)
5. [Authorize with restrictions](#authorize-with-restrictions)
6. [Passphrases, the agent and client config](#passphrases-the-agent-and-client-config)
7. [Safe rotation procedure](#safe-rotation-procedure)
8. [Harden the servers](#harden-the-servers)
9. [Audit what is authorized](#audit-whats-authorized)
10. [Host keys and known_hosts](#host-keys-and-known_hosts)
11. [Storing private keys](#storing-private-keys)
12. [Temporary access for people and AI assistants](#temporary-access-for-people-and-ai-assistants)
13. [Easy-to-miss details](#easy-to-miss-details)
14. [Troubleshooting](#troubleshooting)

## The one rule

**A private key lives only on the machine that uses it. Servers only ever receive the
public half.**

```mermaid
flowchart LR
    subgraph Client["Client (generates and keeps the private key)"]
        PRIV["private key<br/>never leaves"]
        PUB["public key (.pub)"]
        PRIV --- PUB
    end

    subgraph Server["Server"]
        AK["authorized_keys<br/>(public keys only)"]
    end

    PUB -->|"copy this"| AK
    PRIV -.->|"proves possession<br/>during login"| Server

    BAD["Copying the private key to<br/>other machines or chat"] -. "doubles the places it can leak" .-> PRIV

    style Client fill:#0d9488,color:#fff
    style Server fill:#1e293b,color:#fff
    style BAD fill:#7f1d1d,color:#fff
```

Common anti-pattern: generating every key pair on your laptop and copying the private key
onto the machine that will use it. Now the secret exists in two places, and the laptop
copy has no purpose. Generate on the machine that logs in, copy only `.pub`, and verify.

If you inherited a private key and need its public half, derive it. This reveals nothing
secret:

```bash
ssh-keygen -y -f ~/.ssh/<name>
```

## Choosing a key type per use

```mermaid
flowchart TD
    A["Who or what logs in?"] --> B{"A person at a keyboard?"}
    B -->|"yes"| H["ed25519 key with a passphrase,<br/>held in the agent or Keychain"]
    H --> H2["Better: hardware-backed<br/>(FIDO2 ed25519-sk) or a<br/>password-manager SSH agent"]
    B -->|"no, unattended automation"| C["ed25519, no passphrase<br/>(it cannot type one)"]
    C --> D["So restrict it hard:<br/>from=, restrict, command=,<br/>low-privilege user"]
    A --> E{"Temporary access for a<br/>person or an assistant?"}
    E -->|"yes"| F["Short-lived SSH certificate<br/>(expires by itself)"]
```

Notes:

- ed25519 is small, fast and the modern default. RSA 3072+ is still acceptable if a
  system requires it.
- An unattended key with no passphrase is only as safe as the file permissions and the
  restrictions you give it. That is why the next section matters.

## Generate on the client that will use it

```bash
# A person: you will be prompted for a passphrase. -a raises the key-derivation rounds.
ssh-keygen -t ed25519 -a 100 -C "<purpose> <owner> <date>" -f ~/.ssh/<name>

# Automation on the machine that runs the job: empty passphrase by design.
ssh-keygen -t ed25519 -N "" -C "<client>-to-<server> <date>" -f ~/.ssh/<name>
```

- Put purpose, owner and date in the **comment** (`-C`). Months later it is the only way
  to tell keys apart in an `authorized_keys` file.
- Use one key per client-to-server relationship. If it leaks, you revoke one path.
- Permissions must be strict or SSH refuses the key: `~/.ssh` is `700`, private keys are
  `600`.

## Allow one machine to SSH into another

**The rule: to let machine A log in to machine B, put A's public key on B.** The direction
matters, and it is the most common mistake.

```mermaid
flowchart LR
    subgraph A["Machine A (the one that logs in)"]
        APRIV["private key (stays here)"]
        APUB["public key (.pub)"]
    end
    subgraph B["Machine B (the one being logged into)"]
        AK["~/.ssh/authorized_keys<br/>of the ACCOUNT you log in as"]
    end
    APUB -->|"1. copy the public key text"| AK
    A -->|"2. ssh user@B"| B
    B -.->|"3. checks A holds the matching private key"| A
```

Steps:

1. **On machine A**, create a key pair (see the sections above) and print the public half:

   ```bash
   cat ~/.ssh/<name>.pub
   ```
2. **On machine B**, logged in as the account A will use (call it `<user>`), append that line
   to the file and fix permissions:

   ```bash
   mkdir -p ~/.ssh && chmod 700 ~/.ssh
   echo '<paste the public key line here>' >> ~/.ssh/authorized_keys
   chmod 600 ~/.ssh/authorized_keys
   ```

   Or, from A, in one step (it asks for B's password once): `ssh-copy-id -i ~/.ssh/<name>.pub <user>@<B>`.
3. **Test from A:** `ssh -i ~/.ssh/<name> -o IdentitiesOnly=yes <user>@<B>`.

Which file, exactly? It is **the `authorized_keys` of the account you log in as**, not a
global file and not the home folder of whoever set it up:

| Target | Where the public key goes |
|---|---|
| Linux or macOS account `<user>` | `/home/<user>/.ssh/authorized_keys` (macOS: `/Users/<user>/.ssh/authorized_keys`) |
| `root` login | `/root/.ssh/authorized_keys` (usually disabled or restricted) |
| Windows OpenSSH, normal user | `%USERPROFILE%\.ssh\authorized_keys` |
| Windows OpenSSH, administrator | `C:\ProgramData\ssh\administrators_authorized_keys` |
| Cloud VM | The provider's "SSH key" setting or console, and/or the file above for later keys |
| Managed appliance (for example a router or an SSH add-on) | Its own settings page or config option, not a file you edit; a restart may be needed |

Things that make it silently fail:

- **Wrong account.** A key added under `alice` does nothing for `ssh bob@host`.
- **Permissions.** The home folder must not be writable by group or others, `~/.ssh` should
  be `700` and `authorized_keys` `600`. SSH refuses keys otherwise and the only symptom is
  `Permission denied (publickey)`.
- **A different file is configured.** The server's `AuthorizedKeysFile` setting decides where
  it looks. Check with `sudo sshd -T | grep authorizedkeysfile`.
- **Line breaks in the pasted key.** The whole key must be on **one** line.
- **SELinux systems** (RHEL family): restore labels with `restorecon -R ~/.ssh`.
- **Two-way access needs two keys.** For B to log in to A as well, generate a *separate* key
  on B and put its public half on A. Do not reuse A's key.

## Authorize with restrictions

Append the **public** key to `~/.ssh/authorized_keys` on the server (or use
`ssh-copy-id -i ~/.ssh/<name>.pub <user>@<server>`). For anything unattended, prefix the
line with restrictions:

```
from="<client-ip>",no-agent-forwarding,no-X11-forwarding ssh-ed25519 AAAA... <purpose> <owner> <date>
```

| Option | Effect |
|---|---|
| `from="addr,..."` | Only those source addresses may use the key |
| `restrict` | Turns off forwarding, pty, agent and X11 in one go; add back only what you need (for example `restrict,pty`) |
| `command="/path/to/script"` | The key can only run that one command |
| `permitopen="host:port"` | Limits port-forward targets |
| `no-agent-forwarding`, `no-X11-forwarding` | Safe defaults for almost everything |

Cautions learned the hard way:

- **`from=` only works if the server sees the real client address.** If the connection
  passes through a proxy, a container bridge or a NAT layer (for example an add-on that
  proxies a VPN), the server sees an internal address such as a Docker gateway, and a
  correct-looking `from=` will lock the client out. After the first successful login,
  print what the server saw and use *that* in the restriction:

  ```bash
  ssh <user>@<server> 'echo "${SSH_CONNECTION%% *}"'
  ```

  If it is an internal bridge address, `from=` cannot distinguish clients on that server,
  so rely on other controls.
- `restrict` disables port forwarding and pty. If a job tunnels or needs a terminal, use
  `no-agent-forwarding,no-X11-forwarding` instead.
- Prefer a **dedicated low-privilege account** over `root` or a user with passwordless
  `sudo`. An automation key with root is a root shell for whoever steals it.

## Passphrases, the agent and client config

Add a passphrase to an existing key and load it once per login session (macOS example):

```bash
ssh-keygen -p -f ~/.ssh/<name>                       # set or change the passphrase
ssh-add --apple-use-keychain ~/.ssh/<name>           # remember it in Keychain
```

```text
# ~/.ssh/config
Host *
    AddKeysToAgent yes
    UseKeychain yes
    IdentitiesOnly yes

Host <alias>
    HostName <server>
    User <user>
    IdentityFile ~/.ssh/<name>
```

- `IdentitiesOnly yes` stops the client offering every key it has to every host.
- Leave **agent forwarding off**. Use `ProxyJump` to hop through a bastion instead: a
  compromised jump host can use a forwarded agent.
- A passphrase-protected key only works for programs that can reach the loaded agent. That
  is a feature: unattended tools on your laptop lose access when you are logged out.

## Safe rotation procedure

The order is the whole point. **Add the new key, prove it works, only then remove the old
one, and finally prove the old one is dead.** Never remove first.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Server

    C->>C: generate NEW key pair under a temporary name
    C->>S: add NEW public key (old one stays)
    C->>S: test login with ONLY the new key
    S-->>C: success
    C->>C: swap file names so existing scripts keep working
    C->>S: remove OLD public key from authorized_keys
    C->>S: test with the OLD key (expect failure)
    S-->>C: Permission denied
    C->>S: test with the NEW key again (expect success)
    S-->>C: success
    C->>C: delete the old private key everywhere it existed
```

Commands (run on the client unless noted):

```bash
# 1. Generate under a temporary name, on the machine that uses it.
ssh-keygen -t ed25519 -N "" -C "<client>-to-<server> $(date +%F)" -f ~/.ssh/<name>.new

# 2. Authorize the NEW public key on the server. Leave the old key in place.
#    (append the .pub content to ~/.ssh/authorized_keys, with restrictions if possible)

# 3. Prove the new key works on its own.
ssh -i ~/.ssh/<name>.new -o IdentitiesOnly=yes -o BatchMode=yes <user>@<server> 'echo NEW_OK'

# 4. Swap names so existing scripts and configs that reference <name> keep working.
mv ~/.ssh/<name>     ~/.ssh/<name>.old
mv ~/.ssh/<name>.new     ~/.ssh/<name>
mv ~/.ssh/<name>.new.pub ~/.ssh/<name>.pub

# 5. On the server: remove the OLD public key line (match it by fingerprint, below).

# 6. Negative test: the old key must now fail.
ssh -i ~/.ssh/<name>.old -o IdentitiesOnly=yes -o BatchMode=yes <user>@<server> 'echo SHOULD_NOT_WORK'
#    expected: Permission denied (publickey)

# 7. Positive test again, with the real name.
ssh -i ~/.ssh/<name> -o IdentitiesOnly=yes -o BatchMode=yes <user>@<server> 'echo NEW_OK'

# 8. Only now delete every copy of the old private key (and confirm by fingerprint first).
ssh-keygen -lf ~/.ssh/<name>.old
```

Tips:

- Keep one separate session open, logged in with a key you are *not* rotating, until the
  new key is proven. If something goes wrong you still have a way in.
- If a service restarts to apply the change (for example a managed SSH add-on), the first
  connection attempt after the restart can be refused. Retry after a few seconds.
- Match keys by **fingerprint**, never by comment. Comments are free text and often wrong.

## Harden the servers

```bash
# Drop-in file, so you do not edit the distribution's main config.
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf >/dev/null <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
PubkeyAuthentication yes
EOF
sudo sshd -t                       # validate before reloading
sudo systemctl reload ssh          # service name is "sshd" on some distributions
sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin'
```

Only do this after key login works, and keep an existing session open while you test a
new one.

- Keep port 22 off the public internet. Restrict it in the cloud firewall or security
  group to your VPN range or fixed address, or reach the machine only over a VPN overlay.
- `AllowUsers <user>` limits which accounts may log in at all.

## Audit what is authorized

Run this on each server periodically. It prints a fingerprint for every key so you can
spot the ones you do not recognise:

```bash
while IFS= read -r line; do
  [ -z "$line" ] && continue
  case "$line" in \#*) continue;; esac
  echo "$line" | sed -E 's/^(from="[^"]*",|restrict,|no-[a-z0-9-]+,)*//' | ssh-keygen -lf - 2>/dev/null
done < ~/.ssh/authorized_keys
```

Compare against your own list: `ssh-keygen -lf ~/.ssh/<name>.pub` on each client. For every
unknown fingerprint, find which machine holds the matching private key before you remove
it, since an unfamiliar key is often a forgotten automation. To find out, derive the
fingerprint from private keys on the candidate machines:

```bash
ssh-keygen -y -f ~/.ssh/<name> | ssh-keygen -lf -
```

## Host keys and `known_hosts`

There are two different kinds of SSH keys, and people often mix them up:

| | Proves who | Held by | Lives in |
|---|---|---|---|
| **Your user key** | You, to the server | You (private), the server (public) | `~/.ssh/<name>`, server `authorized_keys` |
| **The server's host key** | The server, to you | The server (private), you (public) | server `/etc/ssh/ssh_host_*`, your `~/.ssh/known_hosts` |

`known_hosts` is the list of servers your client has met and the host key each one showed.
It protects you from connecting to an impostor (a "man in the middle").

```mermaid
flowchart TD
    C["You run ssh to a host"] --> K{"Host in known_hosts?"}
    K -->|"no (first time)"| V["Show the fingerprint"]
    V --> OB{"Matches what you<br/>verified out of band?"}
    OB -->|"yes"| S["Save it and connect"]
    OB -->|"no"| X["Stop. Do not connect"]
    K -->|"yes"| M{"Same key as saved?"}
    M -->|"yes"| OK["Connect silently"]
    M -->|"no"| W["WARNING: host identification<br/>has changed. SSH refuses"]
    W --> R{"Expected? (rebuilt server,<br/>reused IP address)"}
    R -->|"yes, confirmed"| RM["ssh-keygen -R host, then reconnect"]
    R -->|"no / unsure"| X
```

How the file behaves:

- **Entries are per name or address, per port, per key type.** A server reached by LAN
  address, by VPN address and by name gets separate entries, and each key type it offers
  (ed25519, rsa, ecdsa) adds more lines. A non-default port is written as `[host]:port`.
  Dozens of lines for a handful of machines is normal.
- **Entries never expire.** Rebuilt machines and reused addresses leave stale lines. A stale
  line is harmless until that address is reused by a different machine, and then you get the
  "host identification has changed" warning.
- **Old entries are not secrets.** They are public identities. Keeping them is not a
  security problem, but they make the file hard to audit.
- **Verify the very first connection.** The fingerprint SSH shows is only trustworthy if you
  check it against the real server. On the server run
  `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`; cloud consoles often print the host
  fingerprints in the boot log.

Useful commands:

```bash
ssh-keygen -F <host>              # show the saved entry for a host (also works if hashed)
ssh-keygen -R <host>              # remove a host; writes a known_hosts.old backup
ssh-keygen -R "[<host>]:<port>"   # remove a non-default-port entry
ssh-keygen -lf ~/.ssh/known_hosts # list the fingerprint of every entry
```

Client settings that matter:

| Setting | Meaning |
|---|---|
| `StrictHostKeyChecking ask` (default) | Ask about unknown hosts, refuse changed ones |
| `StrictHostKeyChecking accept-new` | Add unknown hosts silently, still refuse changed ones. Good for scripts |
| `StrictHostKeyChecking yes` | Never add; unknown hosts fail. Best for production automation after you pre-load keys |
| `StrictHostKeyChecking no` | Accepts *changed* keys too. Disables the protection entirely |
| `HashKnownHosts yes` | Store new entries with hashed host names so a stolen file does not list your servers |

Do not combine `StrictHostKeyChecking=no` with `UserKnownHostsFile=/dev/null` outside
disposable lab machines. It removes the only check against impostors and records nothing.

**Pruning the file safely.** Pruning is optional housekeeping, and the worst case is that you
re-verify a host the next time you connect.

```bash
cp -p ~/.ssh/known_hosts ~/.ssh/known_hosts.bak-$(date +%Y%m%d)      # 1. back up

# 2. list hosts and see which still answer (TCP connect, 3 seconds)
grep -v '^#' ~/.ssh/known_hosts | awk '{print $1}' | tr ',' '\n' | sort -u | while read -r e; do
  case "$e" in \[*\]:*) h=${e#\[}; h=${h%%\]*}; p=${e##*:};; *) h=$e; p=22;; esac
  nc -z -G 3 "$h" "$p" >/dev/null 2>&1 && echo "answers   $e" || echo "no answer $e"
done

# 3. remove only the ones you are sure are gone
ssh-keygen -R <stale-host>

# 4. prove nothing you use broke: strict checking fails if an entry is missing
ssh -o StrictHostKeyChecking=yes -o BatchMode=yes <user>@<active-host> true
```

"No answer" only means the device is off or unreachable right now, so remove entries only for
machines you know are retired.

## Storing private keys

```mermaid
flowchart TD
    K["A private key you must keep"] --> Q{"Who uses it?"}
    Q -->|"you, on your laptop"| P["Passphrase + agent.<br/>Keep an encrypted copy in a<br/>password manager"]
    Q -->|"an unattended job"| M["Lives only on that machine.<br/>Regenerate if the machine is rebuilt;<br/>do not back it up elsewhere"]
    Q -->|"cloud-provider admin key (.pem)"| X["One copy in the password manager.<br/>Delete extra .bak copies.<br/>Use your own keys for daily work"]
```

- **Never paste a private key into a chat, ticket, email or terminal transcript.** It is a
  password. Anything that can read that transcript can log in as you.
- Use a password manager's *SSH key* item type or a secure note. Many managers also offer
  an SSH agent that signs without exposing the key.
- Copy through the clipboard, not the screen, and clear it afterwards:

  ```bash
  pbcopy < ~/.ssh/<name>          # macOS: contents go to the clipboard, nothing is printed
  # paste into the password manager item, then:
  pbcopy < /dev/null              # clear the clipboard
  ```
- Cloud-provider keys (`.pem`, `.key`) are the **original administrator credentials**.
  Keep them out of everyday use and out of backups you do not control.
- If you keep any key file in a synced or backed-up folder, remember the backup is now a
  copy of the key too.

## Temporary access for people and AI assistants

Giving an assistant or contractor standing access is the risky pattern. Better options,
from best to adequate:

1. **A short-lived SSH certificate.** You sign their public key with a CA key you control.
   The certificate stops working by itself:

   ```bash
   ssh-keygen -s ~/.ssh/ca_key -I "temp-access" -n <user> -V +1d ~/.ssh/<name>.pub
   # server: TrustedUserCAKeys /etc/ssh/ca.pub
   ```
2. **Your own key, unlocked in your session.** The assistant can only act while you have
   the key loaded in the agent, so closing your laptop ends its access.
3. **A dedicated key with strong restrictions** (`from=`, `restrict`, a low-privilege
   user), created and authorized by *you*, and removed when the work is done.

Be aware that some AI tooling blocks an assistant from creating and authorizing its own
key on your machines. That is a sensible guardrail: access grants should be a human
decision, not something an assistant arranges for itself.

## Easy-to-miss details

These are the points that are not obvious until they bite.

1. **Deleting a private key file does not revoke it.** A key stops working only when its
   *public* half is removed from every `authorized_keys` file and every cloud provider's key
   list. The reverse also holds: removing the public half does not remove the private copies
   you made. Do both, and check by trying the old key and expecting `Permission denied`.
2. **Synced folders silently copy your keys.** Dropbox, iCloud Drive, Google Drive and
   similar tools sync anything placed in them to every linked device and keep deleted
   versions for a while. Old keys often sit in tutorial or backup folders for years. Search
   for them by name:

   ```bash
   find <sync-folder> \( -iname '*.pem' -o -iname '*.key' -o -iname 'id_*' \) 2>/dev/null
   ```

   Derive each key's fingerprint (`ssh-keygen -y -f <file> | ssh-keygen -lf -`) and compare
   it with your servers' `authorized_keys` to see whether it is still live. Purge deleted
   copies from the provider's web "deleted files" list.
3. **macOS cloud-sync folders block `rm`.** Files in a File Provider folder (for example
   Dropbox under `~/Library/CloudStorage`) carry a `deny delete` access-control entry, so
   `rm` fails with "Permission denied". This is how the integration works, not a lock on your
   file. Delete through Finder (Move to Trash), which syncs the deletion. Copies you make
   from such a folder can inherit the entry; `chmod -N <file>` clears it on a *local* copy.
4. **A key has no creation date.** The only built-in label is the *comment* (`-C`, or
   `ssh-keygen -c` to change it). Keep the real inventory (purpose, owner, date, where it is
   authorized, fingerprint) in a password manager note. Changing the comment never changes
   the key or its fingerprint, so servers do not need updating.
5. **Log fingerprints so you can tell which key is used.** Set `LogLevel VERBOSE` in
   `sshd_config` and the auth log records `Accepted publickey for <user> ... SHA256:<fp>` on
   every login. Keys that never appear for months are candidates for removal.
6. **Cloud admin keys are special.** The key you chose at VM creation is the break-glass
   credential. Keep one copy in a password manager and out of daily use. Do not be alarmed
   that the cloud image puts a copy in `root`'s `authorized_keys` with a forced
   `command="echo 'Please login as the user ...'"`: that line only prints a message and is
   not a root login.
7. **See what is really configured.** `ssh -G <host>` prints the client's effective
   settings, `ssh -v` shows which keys are offered and why one is refused, and
   `sudo sshd -T` prints the server's effective configuration.
8. **Limit how long the agent keeps a key.** `ssh-add -t 8h <key>` forgets it after eight
   hours, `ssh-add -l` lists what is loaded and `ssh-add -D` clears everything.
9. **Old PEM keys are a different format.** A header of `BEGIN RSA PRIVATE KEY` is the legacy
   PEM format; `BEGIN OPENSSH PRIVATE KEY` is the current one. Some tools (including some
   password managers) import only the newer format. Convert a *copy*, never the original:

   ```bash
   cp key.pem /tmp/key.copy && ssh-keygen -p -N "" -f /tmp/key.copy   # rewrites in the newer format
   ```

   Delete the copy as soon as you have imported it.
10. **Secrets in git history are still live.** Deleting a key from the latest commit does not
    remove it from history. Treat any committed key as compromised: rotate it, then scan
    history with a secret-scanning tool.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Permission denied (publickey)` with a correct key | Loose permissions, or the server's `authorized_keys` or home folder is group-writable | `chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys`; fix the home folder |
| Works with `-i`, not without | Client offers other keys first, or `IdentityFile` missing | Set `IdentityFile` and `IdentitiesOnly yes` in `~/.ssh/config` |
| Worked until you added a passphrase | The key is no longer loaded in the agent | `ssh-add` it (macOS: `--apple-use-keychain`) |
| SSH works in a terminal, but a desktop app gets `Permission denied (publickey)` | The app runs SSH in BatchMode, so it cannot prompt for the passphrase, and the key is not loaded in the agent | On macOS, store the passphrase with `ssh-add --apple-use-keychain`, then set `UseKeychain yes`, `AddKeysToAgent yes` and `IdentityFile` in `~/.ssh/config` |
| `Operation timed out` on port 22, before any key prompt | A network block, not a key problem: stopped VM, changed public IP, firewall or security group rule, or Azure just-in-time (JIT) access with no active request | Check the VM state and public IP, then the rules on both the network interface and the subnet. With JIT, request access first |
| Locked out after adding `from=` | The server saw a proxy or bridge address, not the real client | Print `SSH_CONNECTION` after a good login and use that, or drop `from=` |
| `Connection closed` right after a service restart | The SSH service was restarting | Retry after a few seconds |
| New key refused although added | Key added to the wrong user or the wrong account's file | Check `whoami` on the server and that file's owner |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | The server was rebuilt or you reached a different host | Verify the new host key out of band before updating `known_hosts` |
| `Host key verification failed` in a script | Unknown host with `StrictHostKeyChecking yes` or no terminal to ask | Pre-load the key with a verified first connection, or use `accept-new` |
| `UNPROTECTED PRIVATE KEY FILE` | Key file readable by others | `chmod 600 <key>` |
| `rm: Permission denied` on a file in a synced folder | Cloud-sync `deny delete` entry | Delete through Finder, or `chmod -N` on a local copy (see Easy-to-miss details) |
| Cannot tell which key is which | Comments are unreliable | Compare fingerprints with `ssh-keygen -lf` |

## Related guides

- [Secure Remote Access Patterns](../devops/secure-remote-access-patterns.md)
- [Bridging Cloud AI Agents to Home-Network Devices](../genai/tailscale-ollama-homeassistant-bridging.md)
- [Secrets Management Strategies](../devops/kubernetes/secrets-management-strategies.md)

## References

- OpenSSH manual pages: `ssh-keygen(1)`, `sshd(8)`, `sshd_config(5)`, `ssh_config(5)`,
  and the "AUTHORIZED_KEYS FILE FORMAT" section of `sshd(8)`.
