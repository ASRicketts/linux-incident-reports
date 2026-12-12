# Linux wireless troubleshooting

1. Establish symptoms and recent changes.
2. Check NetworkManager and radio state with nmcli device status and rfkill list.
3. Inspect scans with nmcli device wifi list.
4. Identify adapter and bound driver with lspci -nnk or lsusb.
5. Preserve current boot logs with sudo journalctl -k -b.
6. Inspect installed kernels, firmware inventory and package history.
7. Test a previous installed kernel if evidence supports it.
8. Validate association, addressing, routing, ICMP, DNS and HTTPS.

Do not blindly replace firmware or drivers. Missing firmware warnings may coexist with working fallback firmware. Redact network identifiers before sharing logs.
