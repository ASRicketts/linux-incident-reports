# Recovery validation

December 12, 2026.

| Check | Result |
| --- | --- |
| Running kernel | 7.0.0-44-generic |
| Wireless scan | Two access points visible |
| Association | One access point in use |
| Interface | UP |
| IPv4 | Private address assigned |
| Routing | DHCP default route present |
| ICMP | 4/4 replies, 0% loss |
| RTT min/avg/max | 22.408/39.926/73.508 ms |
| DNS | ubuntu.com resolved |
| HTTPS | HTTP/2 200 |

Commands: uname -r; nmcli device wifi list; ip -br addr; ip route; ping -c 4 1.1.1.1; getent hosts ubuntu.com; curl -I --max-time 10 https://ubuntu.com.

These checks establish recovery at test time, not long-term stability or a permanent fix. Network identifiers omitted.
