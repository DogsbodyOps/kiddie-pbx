# kiddie-pbx

A private phone system for children. It's a Christmas present for my daughter and my nieces, so they can pick up a phone and talk to each other.

The idea came from Tin Can, a phone service for kids. I liked the concept but thought the pricing was too high, so this is a self-hosted version built on open source software.

It runs [Asterisk](https://www.asterisk.org/) on a small Azure VM. The system has no connection to the phone network, so the only people the children can call, or be called by, are the ones set up on it.

## Status

Not live yet. The target is Christmas 2026.

- [x] Dialplan and SIP config, carried over from the prototype
- [x] tofu for the VM and DNS record
- [x] Ansible playbook, written but not yet run on the target Ubuntu 24.04 VM
- [x] PJSIP over TLS and SRTP config, written but not yet tested with a real call
- [x] fail2ban config, written but not yet tested with a real failed login
- [ ] Add the firewall rules to the `simple-vm` tofu module (see [Connecting phones](#connecting-phones))
- [ ] Confirm the handsets support TLS and SRTP, and trust the certificate
- [ ] Set up the handsets and test them

## How it works

```text
Daughter's handset ──┐
Niece's handset ─────┼── TLS + SRTP ──> Asterisk on Azure VM
Parent's handset ────┘
```

Each handset registers with Asterisk using its own extension number and password. All audio passes through Asterisk instead of going directly between phones, which keeps things simple when the phones are in different homes. Call setup is encrypted with TLS, and audio with SRTP.

### Extensions

The first digit of an extension says who it belongs to. Asterisk sends that category to the phone being called, so a phone can be set up to use a different ringtone for each group.

| Range | Who | `Alert-Info` value |
| --- | --- | --- |
| `1XX` | Children | `family-sibling` |
| `2XX` | Parents | `family-parent` |
| `3XX` | Grandparents | `family-grandparent` |
| `8XX` | Fun lines (below) | |
| `9XX` | Audio test lines (below) | |

Any other caller sends `family-default`. A phone with no matching ringtone rule uses its normal ring.

Calls ring for 20 seconds, then the caller hears a busy or "didn't connect" tone.

#### Audio test lines

Dial these from any registered handset to check audio.

| Extension | What it does | Checks |
| --- | --- | --- |
| `900` | Plays "hello world" | You can hear the PBX |
| `901` | Echo test: speak and hear yourself back (press `#` to exit) | Audio in both directions |
| `902` | Continuous 1004 Hz tone | Levels and codec |
| `903` | Reads your own extension number back | Caller ID, and that you can hear digits |
| `910` | Plays the custom "ask a grown up" prompt | Generated prompts are installed and playable |

If 900 connects but is silent, check SRTP/TLS settings, RTP ports and NAT, and that the Asterisk sound files are installed. If 901 only works one way, suspect RTP ports or the firewall. `pjsip set logger on` and `rtp set debug on` in the Asterisk CLI show what's happening.

#### Fun lines

Dial these from any registered handset.

| Extension | What it does |
| --- | --- |
| `810` | Joke line: tells a random joke, pauses so you can guess, gives the answer, then "press 1 for another". It doesn't repeat the same joke twice in a row. |
| `820` | Record and playback: say something after the beep (press `#` or stop talking to finish) and hear it back. Press 1 to try again. |

The spoken parts are generated prompts (see [Custom spoken prompts](#custom-spoken-prompts)), so run `ansible-playbook generate-prompts.yml` before dialling them, and redeploy the dialplan (`deploy-asterisk.yml`) for the extensions and the three modules they need (`app_read`, `app_record` and `func_rand`).

- **Adding jokes:** add a `joke-N-q` (question) and `joke-N-a` (answer) pair to `prompts.yml`, then raise `JOKES` in the 810 extension to match. Keep them short and in plain words.
- **Recordings:** each handset has one recording file, `/var/spool/asterisk/tmp/playback-<extension>.sln16`, which its next recording overwrites. It's a child's voice on the server's disk, so delete the files if you don't want them kept.

### Custom spoken prompts

Spoken messages are generated on the PBX with [Piper](https://github.com/rhasspy/piper) text-to-speech, so you can write your own wording instead of using Asterisk's stock prompts.

1. Add or edit entries in `ansible/group_vars/asterisk/prompts.yml`. `name` is the file name (letters, digits and hyphens), and `text` is what the voice says. Short sentences and plain words work best. The voice and speaking speed are set in the same file.
2. Generate them:

   ```sh
   cd ansible
   ansible-playbook generate-prompts.yml
   ```

   This installs Piper and the voice on the first run, then writes `<name>.sln16` (16 kHz) and `<name>.sln` (8 kHz) to `/var/lib/asterisk/sounds/custom/`. Only prompts whose text changed, or whose audio file is missing, are regenerated.
3. Play one from the dialplan with `Playback(custom/<name>)`. Don't add a file extension. Asterisk picks the best format for the call.

Extension `910` plays `custom/ask-a-grown-up`, so dial it after generating to check everything works. The "nobody available" and "invalid number" prompts are ready to swap in for the stock messages in `extensions.conf`.

If 910 connects but is silent, the prompt hasn't been generated. Check `ls /var/lib/asterisk/sounds/custom/` on the PBX. After changing the dialplan, redeploy or run `sudo asterisk -rx "dialplan reload"`.

### Serving handset config and firmware

nginx on the PBX VM serves handset config and firmware over HTTPS, using the same Let's Encrypt certificate as Asterisk. It supports Grandstream and Snom handsets. The Grandstream configs are already set to fetch from `https://<asterisk_public_host>/provision`.

1. Add `vault_provisioning_handsets` to `group_vars/asterisk/vault.yml` (see `vault.example.yml`). Each entry has the handset's MAC address, from the label on the phone, and one of:
   - `config`: a file in `ansible/files/handset_config/`, copied as it is (Grandstream)
   - `template`, `extension` and `name`: a template in `ansible/templates/`, filled in for that extension (Snom)
2. Put any firmware files in `ansible/files/firmware/`. The folder is gitignored.
3. Open inbound TCP 443 on the security group (see [Connecting phones](#connecting-phones)).
4. Run it after `deploy-asterisk.yml`, which requests the certificate:

   ```bash
   cd ansible
   ansible-playbook deploy-provisioning.yml --ask-vault-pass --ask-become-pass
   ```

Files are served from `/provision/`, and firmware from `/provision/firmware/<file>`. Config files for handsets removed from the list are deleted. Nothing outside `/provision/` is served, and there is no directory listing. Check a file with `curl -I https://<asterisk_public_host>/provision/<file>`.

| Handset | File served | Source |
| --- | --- | --- |
| Grandstream GHP611W | `cfg<mac>.xml`, MAC in lower case with no separators, e.g. `cfg000b82aabbcc.xml` | `config:` file, copied |
| Snom D865 | `snom-<MAC>.xml`, written in both upper and lower case, e.g. `snom-000413C10381.xml` | `snom-d865.xml.j2`, rendered |

The config files contain no SIP passwords, which are entered on each handset. Check any new export before committing it. Anyone who knows or guesses a MAC address can download that handset's config, since there's no authentication yet.

#### Grandstream

The exported configs already point config and firmware at this server (`provisioning.config` and `provisioning.firmware`). A handset only upgrades if a firmware file it asks for is in `ansible/files/firmware/`, so with the folder empty nothing changes. To go back to Grandstream's server, set the firmware `serverPath` to `firmware.grandstream.com`.

#### Snom D865

The template `ansible/templates/snom-d865.xml.j2` sets the identity, SIP over TLS on 5061, mandatory SRTP and UK tones. To set up a phone:

1. Add its vault entry, for example:

   ```yaml
   - mac: "00:04:13:xx:xx:xx"
     template: snom-d865.xml.j2
     extension: "201"
     name: Aaron
   ```
2. Run the provisioning playbook.
3. On the phone's web UI, set the setting server to `https://<asterisk_public_host>/provision/snom-{mac}.xml`. The phone fills in `{mac}` itself.
4. Enter the extension's SIP password on the phone under Identity 1. It isn't in the file.

The Snom setting names in the template haven't been tested against a real D865. If something doesn't apply, export the phone's own settings from its web UI and compare the names. If audio fails, try `user_savp` set to `optional`. The nginx access log (`/var/log/nginx/access.log`) shows the exact file name the phone requests.

## Repository layout

| Path | Purpose |
| --- | --- |
| `tofu/` | Azure VM, resource group and Cloudflare DNS record |
| `ansible/deploy-asterisk.yml` | Builds Asterisk 22.11.0 from source, and sets up the config, TLS certificate and fail2ban |
| `ansible/generate-prompts.yml` | Generates the custom spoken prompts listed in `group_vars/asterisk/prompts.yml` |
| `ansible/deploy-provisioning.yml` | Deploys nginx to serve handset config and firmware over HTTPS |
| `ansible/templates/nginx-provisioning.conf.j2` | nginx site for the provisioning server |
| `ansible/templates/snom-d865.xml.j2` | Snom D865 settings, filled in per extension |
| `ansible/files/handset_config/` | Grandstream config exported from working phones, served as `cfg<mac>.xml` |
| `ansible/files/firmware/` | Firmware files to serve (gitignored) |
| `ansible/files/asterisk/` | Asterisk config, including the dialplan in `extensions.conf` |
| `ansible/files/fail2ban-asterisk.conf` | fail2ban jail |
| `ansible/files/certbot-deploy-asterisk.sh` | Copies renewed certificates to Asterisk and restarts it |
| `ansible/templates/pjsip.conf.j2` | SIP config, with extensions filled in from the vault |
| `docs/asterisk-setup.md` | How the original prototype was built, and how the playbook differs from it |

## Deploying

You'll need tofu, Ansible, and access to Azure, Cloudflare and the Backblaze B2 bucket that holds the tofu state.

### 1. Create the VM

```bash
cd tofu
az login
export CLOUDFLARE_API_TOKEN=...
export AWS_ACCESS_KEY_ID=...        # Backblaze B2 key for the tofu state
export AWS_SECRET_ACCESS_KEY=...
tofu init -backend-config=backend.tfbackend
tofu apply
```

### 2. Add the extensions and host

Real names and SIP passwords stay out of this repo because it's public. Both of these files are gitignored, so keep your own copies somewhere safe.

```bash
cd ../ansible
cp inventory.example.ini inventory.ini
cp vault.example.yml group_vars/asterisk/vault.yml
```

Set the VM's address, user, DNS name and certificate email in `inventory.ini`. Add the names, passwords, handset MAC addresses and a Cloudflare API token to `vault.yml`. Give every extension its own strong password, and limit the token to Zone:DNS:Edit on this zone. Then encrypt the vault:

```bash
ansible-vault encrypt group_vars/asterisk/vault.yml
```

### 3. Install Asterisk

```bash
ansible-playbook deploy-asterisk.yml --ask-vault-pass --ask-become-pass
```

The first run compiles Asterisk and requests a Let's Encrypt certificate, so it takes a while, and the DNS record has to exist first. The playbook finishes by checking that Asterisk is listening for TLS and has loaded SRTP. Dial `900` from a registered handset to test audio (see [Audio test lines](#audio-test-lines)).

### Adding someone

1. Pick a free number in the right range.
2. Add it with `ansible-vault edit group_vars/asterisk/vault.yml`.
3. Re-run the playbook.
4. On the handset, enter the extension number, password and server DNS name, using TLS on port 5061 with SRTP required.

## Connecting phones

Phones connect over the internet using PJSIP over TLS, with SRTP required for call audio. Plain SIP isn't offered, and a phone that can't do SRTP can't make calls.

The VM's Azure security group only allows SSH for now, so phones can't reach Asterisk until these inbound rules exist:

| Protocol | Ports | Purpose |
| --- | --- | --- |
| TCP | 5061 | SIP over TLS |
| TCP | 443 | Handset provisioning (see [Serving handset config and firmware](#serving-handset-config-and-firmware)) |
| UDP | 10000-10199 | SRTP call audio |

The `simple-vm` module defines its rules inline and doesn't output the security group's name, so these rules have to be added through a new release of the module.

Exposed SIP servers get scanned and attacked constantly, so check the setup works and use strong extension passwords before opening these ports.

### fail2ban

fail2ban watches Asterisk's security log and is set up to be aggressive. Three failed logins in a day bans an IP from SIP and call audio for a week, and the ban doubles for repeat offenders, up to a year. SSH isn't affected.

Everyone behind a home's public IP shares a ban, so one phone with a wrong password can cut off that whole home. Double-check passwords when setting up a handset. To check for bans and lift one:

```bash
sudo fail2ban-client status asterisk
sudo fail2ban-client set asterisk unbanip <ip>
```

Asterisk restarts when its certificate renews, about every 60 days, which drops any call in progress.

## Roadmap

### Handset provisioning

The provisioning server is built (see [Serving handset config and firmware](#serving-handset-config-and-firmware)). Still to do:

- Template the Grandstream config like the Snom one. The three exports (`config-101.xml`, `config-102.xml`, `config-301.xml`) are about 1,800 lines each and differ in only a handful of values (extension, name, hostname, speed dials), so a shared template would stop them drifting apart. Check `network.port.eth.1.address` first, because the exports contain a static IP that shouldn't be shared between phones
- Authentication for the config files. Anyone who guesses a MAC address can download that handset's config
- Test the Snom template on a real D865
- Do the same for the Sipnetic app settings, if it can import a config

### Grandparents

There are two ways to add them, and they can be mixed:

- **Their own handset:** give them a `3XX` extension, set up like any other phone. No dialplan changes needed. `301` is Nana Shell's.
- **SIP trunk:** connect the system to the phone network so grandparents can use their existing phones, limited to approved numbers.

### SIP trunk rules

A trunk connects a children's phone system to the outside world, so the restrictions have to be in place from the start:

- **Outbound:** children can only call numbers on an allow-list. Everything else is rejected.
- **Inbound:** only calls from approved numbers ring through. Everything else is rejected.
- **Separate dialplan contexts:** trunk calls get their own context, so an outside caller can't reach anything else on the system.
- **Spending cap:** use a prepaid or capped trunk account, so a compromised system can't run up a large bill.
- **Caller ID caveat:** caller ID can be spoofed, so the inbound allow-list helps but isn't proof of who's calling.

Other things to consider later:

- Quiet hours, so phones don't ring at bedtime or during school
- Voicemail, or a friendlier message when nobody answers

## Known gaps

- `allow=opus` has no effect yet because `codec_opus` isn't built. Calls will use G.722 for now.
- The inbound SIP and audio rules aren't in tofu yet, and the playbook doesn't manage firewall rules.
