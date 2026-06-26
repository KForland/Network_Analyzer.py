# Network_Analyzer.exe

A standalone Windows network diagnostic tool. No installation or Python required.

## How to Use

1. Download **Network_Analyzer.exe**
2. Right-click it and select **Run as administrator**
3. A terminal window will open and run the scan — takes about 30–60 seconds
4. When complete, your browser will automatically open with the full report

## Verify Integrity

Before running, confirm the file has not been altered by checking its SHA256 hash.

Open Command Prompt and run:

certutil -hashfile Network_Analyzer.exe SHA256

**Expected hash:**

d8917247bddfe604a5fbed8aa72926847eadbb6b7e67ad64f87f1d18a35ae8b5

If the output matches — you're good. If it doesn't, do not run it.

## What It Checks

- Network interfaces and adapter states
- IP addresses, gateway, and routing table
- DNS servers and resolution speed
- Connectivity and latency to global targets
- Open ports and what process is listening on them
- Every active connection with remote IP ownership (org, ASN, country)
- Devices visible on your local network
- Traceroute to Google DNS and Cloudflare
- Firewall profile status and active rule count

Every remote IP includes a direct link to VirusTotal and AbuseIPDB for one-click threat checks.

## Output Files

Saved in the same folder as the exe after each run:

netcheck_YYYYMMDD_HHMMSS.log    <- text log
netcheck_YYYYMMDD_HHMMSS.json   <- raw data
netcheck_YYYYMMDD_HHMMSS.html   <- interactive report (opens automatically)

## Notes

- Must be run as administrator or results will be incomplete
- Does not modify any system settings
- Does not send any data externally
- Internet connection required for WHOIS lookups on remote IPs
