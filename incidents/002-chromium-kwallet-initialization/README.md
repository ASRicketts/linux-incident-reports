# Incident 002 | Chromium navigation stalls while waiting for KWallet initialization

**Status: Service restored | Exact upstream trigger unverified**

**Incident date:** December 26, 2026

## Summary

Brave and Google Chrome opened normally but failed to load websites, displaying an indefinite loading indicator. Firefox and command-line HTTPS requests worked after correcting a separate DNS fault. A Chromium NetLog showed a user-initiated HTTPS request stopping before recorded proxy resolution, DNS, TCP or TLS events, while an internal HTTP connectivity probe completed successfully.

A temporary browser profile using basic credential storage restored navigation; explicit secure-backend tests did not. Completing the pending KWallet creation dialog immediately restored normal browsing in both browsers. No browser profiles or saved credentials were intentionally deleted, and secure credential storage was not permanently bypassed.

## Relevant environment

| Component | Version or configuration |
| --- | --- |
| OS | Debian 13 (Trixie), amd64 |
| Desktop | KDE Plasma; Wayland reported by Brave |
| Running kernel | 6.12.121+deb13-amd64 |
| Brave | 1.100.62 (Chromium 158), then 1.101.68 |
| Google Chrome | 159.0.8154.58, then 159.0.8154.112 |
| KWallet daemon | kwallet6 6.13.0-1 |
| KWallet Manager | 4:25.04.2-1 |
| libsecret | 0.21.7-1 |
| NSS | 2:3.110-1+deb13u5 |
| D-Bus | 1.16.6-0+deb13u1 |

## Change history

Package logs identify a maintenance window on December 8, 2026 (local time):

| Time | Change |
| --- | --- |
| 23:04:18–19 | D-Bus packages: 1.16.2-2 → 1.16.6-0+deb13u1 |
| 23:04:20 | CA certificates: 20250419 → 20250419+deb13u1 |
| 23:04:22 | Brave: 1.96.59 → 1.100.62; NSS: deb13u4 → deb13u5 |
| 23:04:32 | Chrome: 154.0.8037.57 → 159.0.8154.58 |
| 23:07:12 | Kernel metapackages: 6.12.107-1 → 6.12.121-1 |
| 23:07:22–30 | Proton VPN components and Tailscale upgraded |

No upgrades to KWallet, GNOME Keyring, libsecret or XDG Desktop Portal appeared in the retained filtered upgrade history. This does not establish when those packages were installed or whether configuration or runtime state changed. The precise last known good browser session is not recorded. I had previously dismissed the wallet setup prompt without losing browsing functionality.

## Investigation and observations

| Diagnostic | Result and interpretation |
| --- | --- |
| ICMP to a public IPv4 address | 4/4 replies, 0% loss; basic connectivity available |
| System name resolution | Initially failed; an assigned local DNS server was unreachable |
| Direct DNS queries to public resolver and router | Successful |
| Temporary Wi-Fi DNS replacement | System resolution restored; browser symptoms persisted |
| Forced IPv4 HTTPS with curl | HTTP 301; successful connection and TLS |
| Forced IPv6 HTTPS with curl | Connection failed; disabling IPv6 on active Wi-Fi did not restore browser navigation |
| Firefox navigation | Successful |
| GNOME proxy mode | None; does not rule out all possible proxy configurations |
| Brave secure DNS and host cache | Changes did not resolve symptom |
| Fresh Brave profile | Navigation still stalled |
| Package verification | No discrepancies reported by dpkg -V for NSS, CA certificates and Fontconfig |
| Individual Brave and Chrome upgrades | Both still stalled |
| Temporary basic credential store | Navigation successful |
| Explicit libsecret and KWallet 6 tests | Navigation still stalled |
| Completing KWallet creation | Both browsers immediately restored normal browsing |

One early default-backend control command contained a mistyped hostname. That specific result is not a valid controlled comparison. Correct-hostname fresh-profile and explicit-backend failures, alongside successful basic storage and immediate normal-browser recovery, provide the stronger evidence.

### Network trace

The default-mode NetLog contained 179 events. For the example.com main-frame request (source 285), the last recorded event was `COMPUTED_PRIVACY_MODE`. No later connection or response for that request was recorded during the capture. This is consistent with a wait prior to ordinary network activity, not proof of the exact internal call that was blocked.

An independent Brave captive-portal probe resolved its destination, selected a direct connection, failed an IPv6 attempt with OS error 101, then established IPv4 and returned HTTP 204 in approximately 190 ms. The contrast showed Chromium could perform at least some network operations while ordinary navigation remained blocked.

### Credential-service evidence

- `kwalletd6` was running and registered both `org.kde.kwalletd5` and `org.kde.kwalletd6` on the user bus, along with a KWallet portal implementation.
- GNOME Keyring separately owned `org.freedesktop.secrets`.
- The journal showed Chrome requesting KWallet access without an associated parent window. This warning alone is not proof of the stall.
- A wallet-creation dialog for `kdewallet` was visible during the incident.
- The NSS root-loading warning (-8018) appeared even during the successful basic-storage test, weakening the hypothesis that it was the blocker.

## Root cause assessment

**Immediate cause (strongly supported):** Chromium's credential-store initialization was blocked while the KWallet setup was incomplete. Completing the dialog restored both affected applications without further network changes.

**Likely mechanism:** Chromium's OSCrypt initialization supplies encryption services used by persistent cookie storage. If that initialization remains pending, an ordinary navigation request can wait before starting DNS or transport activity. Internal browser networking that does not depend on the same persistent cookie store may remain functional. This fits the observed trace and upstream reports, but no local stack trace or D-Bus transaction capture established the exact blocked call.

**Trigger (unverified):** The December 8 browser and D-Bus upgrades are temporally correlated candidates. The historical success of dismissing the wallet prompt suggests a possible change in credential initialization or cancellation behavior. No exact regression commit, feature rollout or CVE patch has been causally linked to this incident.

### Upstream research

- [Chromium issue 589334901](https://issues.chromium.org/issues/589334901): similar Debian Trixie navigation hang; a maintainer attributed it to an unresponsive Secret Service backend delaying OSCrypt and referenced a corrective change for M159. This incident persisted on Chrome M159, so equivalence to that bug or applicability of the fix remains unverified.
- [Brave issue 52012](https://github.com/brave/brave-browser/issues/52012): similar indefinite navigation failure associated with KWallet and recovery using basic storage.
- [Helium issue 2695](https://github.com/imputnet/helium/issues/2695): analogous behavior on Chromium 155; another secure backend worked in that reporter's environment, unlike the tests here.
- [Chromium change 7759877](https://chromium.googlesource.com/chromium/src/+/21b80f4fd64669a95201f9d192258355a264dfbb) and [change 7765593](https://chromium.googlesource.com/chromium/src/+/a4cab4afb48c24f4557ec6dc7cbd1bd192fb65b4): April 2026 removal of the legacy synchronous OSCrypt backend. Architectural context, not proof of the December trigger.
- [Debian DSA-6692-1](https://security-tracker.debian.org/tracker/DSA-6692-1): confirms D-Bus 1.16.6-0+deb13u1 is a security update addressing authorization and availability vulnerabilities.
- [D-Bus 1.16.6 upstream release notes](https://chromium.googlesource.com/chromiumos/third_party/dbus/+/refs/tags/upstream/dbus-1.16.6): includes stricter method-reply validation; the daemon-side system-bus change explicitly excludes the session bus. No identified evidence that this caused the wallet issue.

## Recovery and validation

Completed encrypted KWallet setup via the desktop dialog. Normal Brave and Chrome browsing resumed immediately. The basic credential backend was used only as a temporary diagnostic with a disposable profile, not as the production configuration.

No rollback of security updates, disabling certificate validation, permanent reduction of encryption protection or destructive wallet reset was necessary.

Persistence across logout or reboot and automatic wallet unlocking have not yet been validated.

## Diagnostic runbook

For a similar failure, first establish system DNS and HTTPS functionality and compare with a non-Chromium browser. If only Chromium browsers stall, inspect the browser's network trace and OS credential services before reinstalling packages.

```bash
getent hosts example.com
curl -4 -I --max-time 10 https://example.com

dpkg -l | grep -Ei 'kwallet|libsecret|gnome-keyring'
pgrep -af 'kwalletd|ksecretd'
busctl --user list | grep -Ei 'kwallet|secret'
journalctl --user -b --no-pager | grep -Ei 'kwallet|ksecretd|libsecret' | tail -n 40
```

If necessary, use separate fresh profiles to compare default and basic credential storage with the same known-good URL:

```bash
brave-browser --user-data-dir="$(mktemp -d /tmp/brave-control.XXXXXX)" https://example.com
brave-browser --user-data-dir="$(mktemp -d /tmp/brave-test.XXXXXX)" --password-store=basic https://example.com
```

Close each test browser between runs. Do not sign in or store secrets in a basic-storage test profile. Never switch storage backends on an existing profile as an exploratory test; preserve wallets and encrypted browser data. Check for pending wallet creation, unlock or authorization dialogs. Restore secure defaults and validate recovery with the normal profile.

## Separate findings during the investigation

- A configured local DNS resolver was unreachable. Disabling Tailscale-managed DNS alone was insufficient; a temporary Wi-Fi DNS replacement restored system name resolution. This was a real, independent fault.
- GitHub CLI and HashiCorp APT signing keys did not match the required fingerprints. Downloading refreshed vendor keyrings, checking fingerprints, and installing them restored signature verification.
- A duplicate Synaptics DisplayLink source file was disabled while retaining the explicitly signed repository entries.
- APT index refresh subsequently completed without signature errors or duplicate warnings.

## Follow-up

- [x] Restore normal Brave and Chrome navigation.
- [x] Preserve secure credential storage and existing profiles.
- [x] Resolve original APT repository errors.
- [ ] Verify normal browser startup and wallet availability after logout/reboot.
- [ ] Review temporary DNS, IPv6, and Tailscale DNS configuration against the intended network design.
- [ ] Review remaining security upgrades and automatic removal candidates before making further changes.
- [ ] Identify exact trigger only if sufficient evidence becomes available; avoid disrupting the now-working system merely to reproduce it.

## Lessons learned

A successful ping or TLS request proves only that the particular network path tested works. An apparent network outage can instead be a local application dependency failure. Comparing browser engines and controlled credential-backend tests was more discriminating than repeatedly changing network settings. Investigate recent package changes, but do not mistake timestamps or a coincident security update for causal proof.

Public evidence is summarized and sanitized. Raw browser NetLogs, personal identifiers, internal addresses, tokens and screenshots are intentionally excluded.
