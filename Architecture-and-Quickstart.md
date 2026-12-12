# VIRUS Network Router Wiki — Architecture & Quickstart

## Routing Architecture & Quickstart

1. **Packet Capture:** Wintun virtual adapter intercepts outbound IPv4/IPv6 flows at Layer 3.
2. **Rule Engine:** Matches PID/executable path, target host/SNI, CIDR, and port against priority-ordered rules.
3. **Egress Backends:** Routes matching flows through SOCKS5/HTTP/sing-box outbounds (`107` configurable parameters), encrypted DoH, direct bypass, or built-in GreenDPI SNI splitting.

Download the latest portable Win64 build from [Releases](https://github.com/ShinraBanshouNoRyuushin/Versatile-Internet-Router-with-User-system-Stability-VIRUS/releases/latest).
