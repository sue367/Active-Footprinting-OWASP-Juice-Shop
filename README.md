# Lab 4 (Week 5): Active Footprinting & Reconnaissance Report

* **Student Name:** Nurul Suhaila Binti Anissufian
* **Student ID:** 52215125568
* **Class:** L01-B01
* **Lab:** Lab W5:  Active Footprinting Activity 
* **Course:** Bachelor in Cybersecurity
* **Assessment Date & Time:** 24 November 2026, ~23:11 – 23:15 +08

---

## Executive Overview & Scope Boundary

This report documents an authorized active footprinting and service enumeration exercise conducted against a single local training web target, **OWASP Juice Shop** (`http://localhost:3000`). The assessment focused strictly on safe, non-destructive reconnaissance of the web service layer, including HTTP response header inspection and service version probing. No exploitation, brute-force attacks, persistence mechanisms, or destructive actions were performed.

| Assessment Parameter | Recorded Details |
| :--- | :--- |
| **Lab Topic** | Lab 4 (Week 5): Active Footprinting & Reconnaissance |
| **Target Application** | OWASP Juice Shop (`http://localhost:3000`) |
| **Attacker Host** | Kali Linux Virtual Machine (`10.0.2.15/24` on `eth0`, loopback `127.0.0.1`) |
| **Assessment Window** | 24 November 2026, ~23:11 – 23:15 +08 |
| **Testing Scope** | Authorized web service reconnaissance only (curl, whatweb, gobuster, nikto); zero exploitation or disruption |

---

## 1. Own Host Setup (Attacker) 
The reconnaissance commands were executed from a Kali Linux virtual machine. Before probing the target, network interface addresses and routing entries were checked to confirm active interfaces and 
network context. 

![Check Network Interface and Routing Table](Screenshot%202026-11-24%20233136.png)

## 2. Target Setup (Victim) 
The target environment is an intentionally vulnerable web application running locally inside a Docker container on the Kali Linux virtual machine. Hosting the instance locally provides a controlled, predictable training target without relying on external public demo servers 

![OWASP Juice Shop Web Application in Browser](Screenshot%202026-11-24%20231343.png)
• Selected Target: OWASP Juice Shop (Local Docker Instance)<br>
• Target URL: http://localhost:3000<br>
• Container Image: bkimminich/juice-shop (published to host port 3000 via -p 3000:3000)<br>
• Target Address & Port: 127.0.0.1 (localhost), TCP Port 3000<br> 
• Target Type: Intentionally vulnerable web application for authorized security training.<br>

## 3. Finding 1: HTTP Response Header Enumeration (curl -I) 
An HTTP HEAD request was sent to http://localhost:3000 to inspect the server status code and response headers without downloading the full response body. 

![Check HTTP Response Headers with curl](Screenshot%202026-11-24%20234101.png)
• Command Executed: curl -I http://localhost:3000<br>
• Timestamp: Tue, 24 Nov 2026 15:11:51 GMT (23:11:51 +08)<br>
• What It Proves: At 15:11:51 GMT on 24 November 2026, http://localhost:3000 responded to a HEAD
request with HTTP/1.1 200 OK, Content-Type: text/html; charset=UTF-8, Content-Length: 9831, and the 
listed response headers.<br> 
• What It Suggests: A web service is actively serving HTML content on port 3000. The custom X-Recruiting: 
/#/jobs header is characteristic of OWASP Juice Shop, while Access-Control-Allow-Origin: * suggests a 
permissive cross-origin policy.<br> 
• What It Cannot Establish: A 200 OK response and HTTP headers do not prove that specific vulnerabilities 
are exploitable, nor do they reveal internal application logic, secrets, or backend configuration.

## 4. Finding 2: Port State & Service Version Enumeration (nmap -sV) 
A targeted Nmap version scan was executed against localhost on TCP port 3000 to check port state and service fingerprint responses. 
![Nmap Service Scan on Port 3000](Screenshot%202026-11-24%20234433.png)

![Nmap Service Fingerprint Output for OWASP Juice Shop](Screenshot%202026-11-24%20234448.png)
• Command Executed: nmap -sV -p 3000 localhost<br>
• Timestamp: 2026-11-24 23:14 +08 (Tue, 24 Nov 2026 15:14:54 GMT)<br> 
• What It Proves: At 23:14 +08 on 24 November 2026, 127.0.0.1 (localhost) responded with 0.000082s latency, TCP port 3000 was open, and the HTTP probe payload returned HTML containing <title>OWASP Juice Shop</title>.<br>
• What It Suggests: Despite Nmap's ppp? service label, the returned HTTP response confirms that port 3000 
serves the OWASP Juice Shop web application rather than a PPP service.<br>
• What It Cannot Establish: Automated service fingerprinting did not cleanly identify the service (1 service unrecognized despite returning data), showing that summary service labels alone cannot be treated as conclusive proof of service type or security vulnerabilities.

## 5.`robots.txt` Discovery (`curl -i`)
Requesting `/robots.txt` via `curl -i http://localhost:3000/robots.txt` retrieves the crawler rules file and HTTP headers directly from the web server to identify restricted or interesting paths.

![Check robots.txt via curl](Screenshot%202026-12-06%20095719.png)
 
- The server returns `HTTP/1.1 200 OK` (`Content-Type: text/plain; charset=utf-8`) with `User-agent: *` and `Disallow: /ftp`.<br>
- The `Disallow: /ftp` rule highlights `/ftp` as a path excluded from crawlers that merits further web review.

## 6. Web Technology Fingerprinting (`whatweb -v`)
Running `whatweb -v http://localhost:3000` sends active HTTP probes to detect web technologies, page title, script types, and HTTP headers returned by the target application.

![Web Technology Fingerprinting with whatweb](Screenshot%202026-12-06%20095757.png)
  
- WhatWeb reports `Status : 200 OK` and `Title : OWASP Juice Shop`, with `IP` and `Country` showing `<Unknown>` since the application is hosted locally.<br>
- Detected elements include `HTML5`, `Script[module]`, `X-Frame-Options[SAMEORIGIN]`, and `UncommonHeaders` (`access-control-allow-origin`, `x-content-type-options`, `feature-policy`, `x-recruiting`).

## 7. Web Directory Enumeration (`gobuster dir`)
Running `gobuster dir -u http://localhost:3000 -w /usr/share/wordlists/dirb/common.txt -t 20` actively tests common path names from a wordlist against the target web server to discover valid endpoints.

![Directory Enumeration with gobuster](Screenshot%202026-12-06%20095818.png)
 
- Gobuster identifies wildcard/SPA catch-all behavior because a non-existent path (`/4a29e3f5-bede-429c-b08f-a4c124c21c76`) returns `200` with `Length: 9831`.<br>
- Because non-existent routes return `200` (`Length: 9831`), Gobuster stops and prompts to exclude the wildcard length/status code or enable wildcard handling so real distinct endpoints can be separated from fallback responses.

## 8. Web Server Vulnerability & Misconfiguration Scan (`nikto`)
Running `nikto -h http://localhost:3000 -maxtime 60s` performs an active scan against port `3000` within a 60-second limit to inspect headers, configuration traits, and exposed paths.

![Nikto Scan Start and Header Findings on Port 3000](screenshots/Screenshot%202026-12-06%20100131.png)

![Nikto Scan Summary and 60s Timeout Output](screenshots/Screenshot%202026-12-06%20100144.png)

- Nikto reports `75 item(s)` on `127.0.0.1:3000` (`Server: No banner retrieved`), noting `access-control-allow-origin: *`, `x-recruiting: /#/jobs`, and the `/ftp/` entry in `/robots.txt`.<br>
- Many backup, archive, and certificate paths (such as `/backup.war`, `/127.0.0.1.tar.lzma`, `/dump.tar.lzma`, `/dump.jks`, `/site.cer` under `CWE-530`) are flagged due to the SPA `200` fallback response, and the scan terminates after reaching the `60`-second maximum execution time.

## Conclusion
Active web footprinting activities were carried out on a single target, OWASP Juice Shop (`http://localhost:3000`), using `curl`, `nmap`, `whatweb`, `gobuster`, and `nikto`. Together, these checks confirmed the application is running on port `3000`, exposed headers like `Access-Control-Allow-Origin: *` and `X-Recruiting: /#/jobs`, pointed to `/ftp` in `robots.txt`, and showed how Single Page Application (SPA) `200` fallback responses (`9831` bytes) can create false positives during path and server scans. Overall, using several focused web tools on one target gives a clearer picture of what is exposed and helps separate real findings from default app responses.
