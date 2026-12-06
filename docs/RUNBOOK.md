# Runbook

Start here when something needs doing or something looks wrong. This page links to the detailed docs instead of repeating them.

Node commands run over your usual SSH session. `bcli` and `node-audit` come from the `mini-pc` repo.

## Recurring tasks

| When | Task | Details |
|---|---|---|
| 1st of each month | The TestFlight workflow starts and waits for you. Approve it (Actions tab, Review deployments), then open TestFlight on the phone and tap Update | [Monthly build](#monthly-build) |
| Monthly | Check [Tor.framework releases](https://github.com/iCepa/Tor.framework/releases) and [Tor news](https://blog.torproject.org/) | [Updating Tor](#updating-tor) |
| On a Tor security release | Update Tor in the app and ship a build, within the node's response targets (`mini-pc` `SECURITY-PLAN.md`) | [Updating Tor](#updating-tor) |
| Each iOS update | Open the app, unlock, and refresh | [Troubleshooting](#troubleshooting) if anything fails |
| Weekly | Node upkeep: read the audit line, reboot if asked | `mini-pc` `README.md`, Maintenance |
| Yearly, early November | Renew the distribution certificate and profile. The workflow warns 45 days ahead | [Renewing signing](#renewing-signing) |
| Yearly | Renew the Apple Developer Program membership. Builds stop if it lapses | developer.apple.com, Membership |

**A TestFlight build stops opening 90 days after upload.** A missed month is fine. Three in a row isn't.

## Troubleshooting

Find the message the app shows, then work down the checks. Most problems are the network or the node, not the app.

| The app says | Likely cause | Check and fix |
|---|---|---|
| Tor couldn't connect to its network | The network blocks Tor. Some Wi-Fi, VPNs and content filters do | Switch between Wi-Fi and cellular. Turn off any VPN or filter. Check the phone's date and time are set automatically, since Tor fails with a wrong clock |
| Your server isn't reachable on Tor yet | The node, Tor or the onion service is down, or the phone's key isn't authorized. With client auth, a wrong key looks the same as an offline server | [Server unreachable](#server-unreachable) |
| Your server reported an error. It may still be syncing | Bitcoin Core or electrs is syncing, reindexing or restarting | `sudo bcli getblockchaininfo` (is `initialblockdownload` false?) and `journalctl -fu electrs`. Wait for them to catch up |
| The connection to your server failed or dropped | A brief Tor or electrs hiccup | Tap refresh. If it keeps happening, see [Server unreachable](#server-unreachable) |
| Tor stopped unexpectedly | A Tor crash inside the app | Close the app from the app switcher and reopen it. If it repeats, open an issue |
| Resetting Tor, then Couldn't update | The app's automatic recovery from a stalled connection gave up after 3 minutes | Tap refresh. If it keeps happening, see [Server unreachable](#server-unreachable) |
| This data can't be read, which is expected after a Face ID change | A face was added or Face ID was reset. This is by design (`DESIGN.md`, decision 4) | [Face ID changed](#face-id-changed) |
| Couldn't create secure storage | The phone has no passcode or no Face ID | Set both up in iOS Settings, then try again |
| Couldn't unlock | Face ID didn't match, or was cancelled | Try again. This never erases anything |
| Not connected (on an address page) | The page opened before the connection finished | Go back and refresh, or tap Load Transactions once connected |

**The app won't open at all from the home screen:** the TestFlight build has probably expired. Open TestFlight and tap Update. If there's no newer build, run the workflow ([Monthly build](#monthly-build)).

**Balances look wrong:** don't trust the app until you know why. Run `sudo node-audit` on the node and follow the node's incident plan if it fails (`docs/SECURITY.md`, Incident response).

**Settings, Connection history** keeps counts of each kind of outcome on the phone. A rising count for one kind points at its cause.

### Server unreachable

Work down this list on the node, stopping at the first thing that's wrong.

1. **Is the node up and are the services running?**
   ```sh
   systemctl status tor bitcoind electrs --no-pager
   ```
2. **Is the onion service configured and published?**
   ```sh
   sudo runuser -u debian-tor -- tor --verify-config -f /etc/tor/torrc --quiet
   sudo journalctl -u tor --since "1 hour ago" --no-pager | tail -30
   ```
   Look for errors about `HiddenServiceDir /var/lib/tor/electrs/`. After a restart, publishing can take a few minutes.
3. **Does the phone's key match the node's?** On the phone, open Settings, This phone's public key. On the node:
   ```sh
   sudo cat /var/lib/tor/electrs/authorized_clients/iphone.auth
   ```
   The two lines must match exactly. If they don't, [replace the key](#replacing-the-phones-key).
4. **Is the phone using the right address?** Compare Settings, Server with `sudo cat /var/lib/tor/electrs/hostname`.
5. **Does the node have Tor connectivity?** `journalctl -u tor` should show `Bootstrapped 100%`. If the node's network or the Tor network is having trouble, wait and try again.

If all five look right, try the phone on another network, since the phone's network might be the problem after all.

## Procedures

### Replacing the phone's key

Used after a Face ID change, on a new phone, or if the key may be exposed. **Overwrite the file in one step, never delete it.** With no client files, Tor stops requiring client auth and anyone with the address could connect.

On the phone, copy the line under Settings, This phone's public key (Send to Mac works; it's public). Then on the node:

```sh
echo 'descriptor:x25519:PASTE_THE_NEW_KEY' | sudo -u debian-tor tee /var/lib/tor/electrs/authorized_clients/iphone.auth
sudo systemctl restart tor
sudo scripts/06-lock-down.sh   # from the mini-pc repo: the audit watches authorized_clients
sudo node-audit                # expect 0 failed, then copy the new baseline to your Mac as usual
```

### Face ID changed

The app's data is locked forever after a new face is added or Face ID is reset. Your coins aren't affected; you're only re-pairing a viewer.

1. In the app, tap **Erase and Start Over**, then **Get Started**. The app makes a new key.
2. [Replace the phone's key](#replacing-the-phones-key) on the node.
3. Enter the onion address (`sudo cat /var/lib/tor/electrs/hostname`) and add your addresses again. Labels don't survive, so keep your list of watched addresses somewhere safe, like a password manager.

### New phone

Nothing transfers: the app's data is kept out of backups and iCloud on purpose.

1. On the new phone, install TestFlight, accept the invite, and install electrs-watch. Turn off Automatic Updates for it.
2. Set it up as in [Face ID changed](#face-id-changed), steps 1 to 3, using the new phone's key.
3. On the old phone, open Settings and choose Erase Everything, or delete the app. Its key stopped working when you replaced the file.

**If the old phone was lost or stolen**, follow `docs/SECURITY.md`, Incident response, instead.

### Rotating the onion address

Optional, for when the address may have leaked. Client auth still protects the service, so this isn't urgent.

```sh
sudo systemctl stop tor
sudo rm /var/lib/tor/electrs/hs_ed25519_secret_key /var/lib/tor/electrs/hs_ed25519_public_key /var/lib/tor/electrs/hostname
sudo systemctl start tor
sudo cat /var/lib/tor/electrs/hostname   # the new address
sudo scripts/06-lock-down.sh             # from the mini-pc repo: the audit watches the service key
sudo node-audit
```

Leave `authorized_clients` alone. On the phone, enter the new address under Settings, Server, Change Address.

### Monthly build

1. The workflow starts on the 1st at 09:17 UTC. To run it another time: `gh workflow run testflight.yml`.
2. Approve it: the repo's Actions tab, the TestFlight run, Review deployments, tick `testflight`, Approve and deploy.
3. Watch it with `gh run watch`.
4. When App Store Connect finishes processing, open TestFlight on the phone and tap Update.

**If the run fails:** `gh run view --log-failed` shows the failing step. Common causes:

| Symptom | Fix |
|---|---|
| Stuck waiting | Nobody approved it yet. See step 2. Unapproved runs expire after 30 days |
| `Run tests` fails | A real regression. Reproduce with `scripts/test.sh` locally |
| Error 90592, export compliance | `ITSAppUsesNonExemptEncryption` and App Store Connect disagree. See `docs/OPEN-SOURCE.md`, Encryption export |
| Warning about the certificate or profile expiring | [Renew signing](#renewing-signing) |
| Signing or authentication errors | A secret is wrong or was revoked. Check `gh secret list --env testflight` and redo the matching step in `docs/RELEASING.md` |

### Renewing signing

The certificate and profile expire around November 3 each year. Redo `docs/RELEASING.md` steps 3 to 5, which replaces three secrets: `APPLE_DISTRIBUTION_P12`, `APPLE_DISTRIBUTION_P12_PASSWORD` and `TESTFLIGHT_PROFILE`. The new profile must use the new certificate. The API key doesn't expire.

Then run the workflow once to check. Once it works, revoke the old certificate on developer.apple.com.

### Updating Tor

Follow `Vendor/TorFramework/VENDORED.md`, Updating. Merge through a pull request, then run the [monthly build](#monthly-build) early so the fix reaches the phone.

### Changing the code

`main` is protected: every change goes through a pull request with passing CI.

```sh
git switch -c my-change
# edit, commit
git push -u origin my-change
gh pr create
```

After merging, sync your copy with `git switch main && git pull --ff-only`. If git says the branches have diverged and your local commits are already in the merged PR, use `git pull --rebase`, which drops them.

## Emergencies

These are in `docs/SECURITY.md`, Incident response:

- phone lost or stolen
- key or onion address exposed
- `node-audit` failing

For a suspected leak of the signing secrets, see `docs/RELEASING.md`, Security model.
