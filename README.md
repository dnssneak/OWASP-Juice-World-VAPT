# Web Application VAPT Assessment

A professional VAPT assessment of an intentionally vulnerable OWASP Juice Shop instance conducted in a controlled Kali Linux laboratory.

## Scope

Target: OWASP Juice Shop  
Host: 127.0.0.1:3000  
Environment: Kali Linux

## Tools

Burp Suite, Nmap, cURL, Docker

## Findings

| ID | Vulnerability | Severity |
|---|---|---|
| V-01 | SQL Injection | Critical |
| V-02 | DOM Based XSS | High |
| V-03 | Broken Access Control / IDOR | High |
| V-04 | Sensitive Information Exposure | Medium |
| V-05 | Verbose Error Disclosure | Low |
| V-06 | Missing Content Security Policy | Low |
| V-07 | Weak Password Recovery | High |

## Documentation

See `OWASP-Juice Shop VAPT Assessment-Report.md` for the complete assessment, evidence, impact analysis, and remediation recommendations.

## Disclaimer

For educational purposes and authorized security testing only.
