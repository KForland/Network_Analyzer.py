# Network_Analyzer

A standalone Windows network diagnostic tool. No installation required.

## How to Use

1. Right-click **Network_Analyzer.exe**
2. Select **Run as administrator**
3. A terminal window will open and run the scan — this takes about 30–60 seconds
4. When complete, your browser will automatically open with the full report

## What It Does

Scans your machine and produces a color-coded report covering:

- Network interfaces and adapters
- IP addresses, gateway, and routing
- DNS servers and resolution
- Connectivity and latency to global targets
- Open ports and what's listening on them
- Active connections and who they belong to
- Devices on your local network (ARP)
- Traceroute to Google and Cloudflare DNS
- Firewall status

Every remote IP in your connections includes a direct link to VirusTotal and AbuseIPDB so you can check them with one click.

## Output Files

Each run saves three files in the same folder as the exe:

netcheck_YYYYMMDD_HHMMSS.log   <- text log
netcheck_YYYYMMDD_HHMMSS.json  <- raw data
netcheck_YYYYMMDD_HHMMSS.html  <- the report (also opens automatically)

## Notes

- **Must be run as administrator** or some results will be incomplete
- Does not modify any system settings
- Does not send any data externally
- The WHOIS lookups require an internet connection to identify remote IPs
