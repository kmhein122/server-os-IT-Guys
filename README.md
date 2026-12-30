# IT Guys - Server OS Group Submissions

192-442 Server Operating System, International College, Siam University

This repository contains the group submissions of IT Guys.

## Group Members

| Name | Student ID |
| --- | --- |
| Thet Htoo Naing | 6705140009 |
| Ye Zayar Aung | 6705140012 |
| Kaung Myat Hein | 6705140002 |
| Paing Thu Kha Kyaw | 6705140018 |
| Kyawt Kay Khine | 6705140042 |

## Group Submissions

| Lab | Topic | File |
| --- | --- | --- |
| Lab 4 | Web Server with Apache2 | [IT_Guys_Lab4_Apache_Report.pdf](lab4/IT_Guys_Lab4_Apache_Report.pdf) |

### Lab 4: Web Server with Apache2

In-class exercise report on web traffic, HTTP status codes, request methods and fault diagnosis, completed on Ubuntu 24.04 LTS with Apache/2.4.58 (Ubuntu). Report date: 29 September 2026.

**Server setup**

- Installed Apache2 and confirmed it was running and listening on port 80
- Deployed a custom website (`index.html` and `about.html`) with file permissions `-rw-r--r--` (644)
- Configured two name-based virtual hosts on the same IP address and port: `site1.lab.local` ("Site One") and `site2.lab.local` ("Site Two")
- Hardened the configuration so the `Server` header shows only `Apache`, directory listing is disabled (`-Indexes`), and the `X-Content-Type-Options`, `X-Frame-Options` and `X-XSS-Protection` security headers are present
- Checked the main and per-site access and error logs, and verified that the default site and both virtual hosts return three different page titles

**Exercise tasks**

- **Task 1 - Traffic and status codes:** counted status codes in the access log (18 × `200`, 4 × `404`), explained why virtual-host requests are missing from the main `access.log` (each virtual host has its own `CustomLog`), and compared the `User-Agent` and `Referer` of browser and `curl` requests
- **Task 2 - HTTP methods:** tested GET, POST, PUT and DELETE against the server (200, 200, 405 and 405), recorded the `Allow: HEAD,GET,POST,OPTIONS` header, and explained why POST returned 200 on a static site and how 404 differs from 405
- **Task 3 - GET vs POST with CGI:** used a CGI echo script to show that GET sends data in the URL query string while POST sends it in the request body, and why passwords must never be sent by GET. This task also documents fixing a CGI failure (`AH01257: unable to connect to cgi daemon`, HTTP 503) by switching from the threaded MPM with `mod_cgid` to the prefork MPM with `mod_cgi`
- **Task 4 - Diagnosis:** predicted, observed and diagnosed five faults from log evidence: file permissions (`chmod 000` → 403), missing index file with `-Indexes` (403), disabled virtual host (200 with the wrong site's content), stopped Apache service (connection refused, no status code), and a configuration typo (`ServerNaem`) that made `configtest` fail while the site stayed up on the last good configuration
- **Review questions:** `sites-available` vs `sites-enabled`, why `ServerTokens Prod` should be set in production, the first checks for a 403 error, and why editing HTML does not require reloading Apache

The report also includes appendices with the submitted report file (`/root/lab4-report.txt`) and the full terminal transcripts for the setup steps and the in-class exercise.
