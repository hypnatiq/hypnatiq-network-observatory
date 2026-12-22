# Hypnatiq Network Observatory

I built HypNO to answer a question I kept asking while troubleshooting my Windows PC. Which application opened this connection? I wanted to see the process, the destination and the time together so I could decide what to check next before blocking anything.

[Visit the HypNO project website](https://hyp-no.netlify.app/)

## How I investigate a connection

I start with the time, destination and port. I check which process or service Windows can identify and compare that information with the packet capture. When I can find the executable, I also check its publisher and digital signature.

An IP address can tell me where traffic went. Identifying the application takes more evidence. I keep what I observed on the PC separate from what outside services report. If I can’t match a connection to a process, I record what’s missing and what I would check next.

## What HypNO is

HypNO is a Windows network-observation and investigation project. It connects live TCP and UDP activity and imported PCAP or PCAPNG captures to the responsible process, service, executable, publisher, and digital signature when Windows can provide that identity.

I use the following optional tools and services to review packet and destination details.

- VirusTotal
- AbuseIPDB
- GreyNoise
- ThreatFox
- MaxMind GeoLite
- TShark

HypNO keeps locally observed evidence separate from third-party provider reports. It uses the combined evidence to help classify activity as expected, suspicious, known malicious, or unresolved when the available evidence supports that conclusion.

The workflow helps a user understand what happened before making a reviewed Allow or Block decision. After the user decides, HypNO writes a reversible rule to Windows Defender Firewall with Advanced Security and records the change for later review or recovery.

## What HypNO helps a user do

- Import PCAP and PCAPNG captures and review live TCP and UDP activity
- Connect supported activity to the responsible process, service, executable, publisher, and digital signature
- Organize packet and destination evidence with TShark and MaxMind GeoLite
- Add optional context from VirusTotal, AbuseIPDB, GreyNoise, and ThreatFox
- Separate confirmed local facts from third-party provider results
- Classify activity only as far as the available evidence supports
- Review an Allow or Block decision, then write the selected rule to Windows Defender Firewall with Advanced Security
- Record what changed, whether the response worked, and how to recover it

## Relationship to antivirus

HypNO complements antivirus rather than replacing it.

Antivirus products focus on file, behavior, and endpoint protection. HypNO focuses on investigating an application's network activity:

- What destination did it contact?
- Which process caused the connection?
- What evidence exists locally?
- What do external intelligence sources report?
- What remains uncertain?
- What network response should be reviewed?

A confirmed provider match can support a malicious or suspicious classification. A clean, unknown, or missing result is not treated as proof that an application or destination is safe.

## How the evidence is presented

HypNO keeps three things distinct:

1. **Observed locally:** the process, executable, connection endpoints, timestamps, signature details, and Windows-reported state.
2. **Reported by an external source:** the result returned by a selected intelligence or reputation provider at that time.
3. **Still unresolved:** anything the available evidence cannot safely establish.

HypNO shows the source and limits of each result so the user can make a reviewed decision instead of relying on one label.

## What is included

- Public product and architecture documentation
- An explanation of the investigation workflow and safety boundaries
- Comparison and capability pages
- Seven selected interface screenshots that do not expose machine paths, network addresses, installed application details, or firewall-rule information
- Clear labels for what was observed, what information is optional, what action is proposed, and what was actually verified

## What remains private

- The Windows application and service source code
- Private correlation, decision-support, and firewall-rule implementation details
- Credentials, API keys, tokens, signing material, customer data, and captured personal traffic
- Local databases, machine paths, private endpoints, and test captures
- Any material that could expose a real system or enable an unsafe security-control change without review

I keep the source code private. This repository explains how I review connections and includes selected examples from development.

## Current status

The screenshots show the HypNO 0.80 development interface. They illustrate how I review a connection. Some connections still need additional evidence to identify the application. An outside reputation check alone cannot establish that a connection is safe.

Hypnatiq Network Observatory is the project name. I call the Windows application HypNO. These examples illustrate a development build. They do not establish production readiness.

## Where to start

1. Read [docs/architecture.md](https://github.com/hypnatiq/hypnatiq-network-observatory/blob/main/docs/architecture.md) to follow the evidence flow.
2. Read [docs/privacy-safety-and-limitations.md](https://github.com/hypnatiq/hypnatiq-network-observatory/blob/main/docs/privacy-safety-and-limitations.md) for the limits and safety model.
3. Review [screenshots/README.md](https://github.com/hypnatiq/hypnatiq-network-observatory/blob/main/screenshots/README.md) and the seven selected screenshots.
4. Read [docs/publication-review.md](https://github.com/hypnatiq/hypnatiq-network-observatory/blob/main/docs/publication-review.md) before adding source material or captures.

## What I learned

When I hand off a connection for review, I want the next person to know what I saw, where the information came from and which question is still open. I designed HypNO to keep those details with the decision and the steps to undo a firewall change.

Copyright 2026 Hanzley Philippeaux. See [LICENSE.md](https://github.com/hypnatiq/hypnatiq-network-observatory/blob/main/LICENSE.md) and [SECURITY.md](https://github.com/hypnatiq/hypnatiq-network-observatory/blob/main/SECURITY.md).

