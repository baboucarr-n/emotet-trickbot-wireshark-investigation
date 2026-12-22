# Tracing an Emotet + TrickBot Infection in Wireshark

I have been using Wireshark for about 5 months, so I am still learning. I am a practical person, and theory alone was not enough for me. I kept wondering how a real incident actually looks at packet level.

Since I am not working yet, I decided to simulate that experience myself. I found a real case, studied it, and applied what I have been learning in Wireshark step by step.

This is not an expert report. It is how I actually did the investigation, mistakes and all.

## The case

- **Case:** Emotet infection with TrickBot
- **Capture date:** 14 June 2018
- **Source:** Malware-Traffic-Analysis.net, gtag del8
- **Tool:** Wireshark on Parrot OS
- **Victim in the pcap:** 10.6.14.101
- **Capture:** 16,523 packets, about 1 hour 24 minutes

## What I traced

1. A Word document pretending to be from the IRS, downloaded from estepona.dpsoft.es
2. A second download, bgj7, from ipgce.com. The name and content type did not look normal
3. Emotet command and control traffic to 96.94.189.130 on port 443, with repeated POST requests
4. TrickBot traffic to 185.159.129.33 on port 447 and 188.124.167.132 on port 8082, including the /del8/ URL
5. DNS, HTTP, TLS, Protocol Hierarchy and Conversations, to understand who talked to who

Small packets were sometimes the most important. TLS was most of the bytes, but I could not read it. I could still learn from the pattern, ports and timing.

## What is in this repo

- [Read my full investigation notes (PDF)](notes/How-I-am-doing-the-investigation-step-by-step.pdf)
- `notes/` - my full investigation notes, step by step, in PDF, docx and txt
- `screenshots/` - screenshots from Wireshark and terminal as I worked

## What is not in this repo

I did not upload the pcap, the original zip, or any extracted files. Those stay in my local evidence and working folders, and they are blocked by `.gitignore`.

If you want to try the same case, get it from Malware-Traffic-Analysis.net yourself.

## What I learned

Concepts I did not really understand at first: C2, beaconing, hard-coded IPs with no DNS, strong and weak IoCs, content type lying, and why TCP conversations split by port.

I also expected SMB and I was wrong. There was no SMB in this capture. That taught me to write what I see in the packets, not what I expected to see.

I still cannot read TLS and I did not analyse what was inside the downloaded files. But now I can follow a chain from DNS to download to C2, put the timeline in order, and explain it in my own words. That is honest progress for me.

## Tools

Wireshark, Parrot OS, LibreOffice Writer for notes