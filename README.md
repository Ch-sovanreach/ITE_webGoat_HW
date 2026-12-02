# ITE_webGoat_HW
# OWASP WebGoat — Access Control & Parameter Pollution Writeups

**Author:** Ches Sovanreach (`reachh`)  
**Course:** IT-Expert / Web Security Homework  
**Target Lab Environment:** OWASP WebGoat (`lab.0x11.space/WebGoat`)

## Overview
This repository contains step-by-step security lab writeups, exploitation walkthroughs, and remediation notes covering broken access control and parameter handling vulnerabilities in OWASP WebGoat.

## Completed Lessons

| # | Vulnerability / Lesson | Writeup | Key Techniques & Tools |
|---|---|---|---|
| 1 | **Insecure Direct Object References (IDOR)** | [lessons/idor.md](lessons/idor.md) | Enumerating user profile IDs (`GET`/`PUT`), modifying JSON role/color attributes via Burp Suite Repeater |
| 2 | **Missing Function Level Access Control** | [lessons/missing-function-level-access-control.md](lessons/missing-function-level-access-control.md) | Discovering hidden endpoints in Browser DevTools, switching HTTP methods (`POST` to `GET`) to retrieve unauthorized user hashes |
| 3 | **HTTP Parameter Pollution (HPP)** | [lessons/http-parameter-pollution.md](lessons/http-parameter-pollution.md) | Injecting duplicate query/body parameters to bypass server-side recipient validation |

## Repository Structure
```text
├── lessons/
│   ├── idor.md
│   ├── missing-function-level-access-control.md
│   └── http-parameter-pollution.md
├── pictures/
│   ├── http-param/
│   ├── idor/
│   └── missing-func/
└── README.md