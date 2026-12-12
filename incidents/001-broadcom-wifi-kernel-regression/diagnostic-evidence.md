# Diagnostic evidence

## Triage
Commands used:
```bash
nmcli device status
rfkill list
nmcli device wifi list
lspci -nnk | grep -A 4 -Ei 'network|wireless'
sudo journalctl -k -b | grep -Ei 'wifi|wlan|wireless|firmware|brcm|iwlwifi|rtw|ath'
```
Wi-Fi was not radio-blocked; scan returned no access points. Broadcom BCM43602 detected with brcmfmac bound.

## Failure excerpts
```text
brcmf_msgbuf_query_dcmd: Timeout on response for query command
brcmf_cfg80211_get_channel: chanspec failed (-5)
brcmf_cfg80211_scan: scan error (-5)
```
Error -5 is EIO; missing firmware requests returned -2 (ENOENT).

## Change correlation
```bash
uname -r
ls /boot/vmlinuz-*
ls -l /lib/firmware/brcm/brcmfmac43602*
tail -n 80 /var/log/apt/history.log
```
Generic firmware files brcmfmac43602-pcie.bin.zst and brcmfmac43602-pcie.ap.bin.zst were present. APT history showed the -48 installation preceding observed failure.

## Comparison
Both boots reported firmware 7.35.177.61 (r598657) and missing board-specific firmware, configuration and blob files. The older boot did not show the same timeouts in supplied logs and successfully associated. Missing firmware warnings alone do not explain the difference.

## Retention baseline
```bash
dpkg -l | grep '7.0.0-44'
apt-mark showmanual | grep '7.0.0-44'
```
Eight matching packages installed; only linux-headers-7.0.0-44-generic listed as manual. No subsequent changes verified.
