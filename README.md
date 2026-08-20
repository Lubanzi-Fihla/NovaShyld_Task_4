NovaShyld Task 4
Web Application Security Testing
Objective
The objective of this task was to perform web application security testing within a controlled laboratory environment using DVWA (Damn Vulnerable Web Application) and Burp Suite.

Environment
Attacker Machine

Kali Linux 2026.2
IP Address: 10.0.2.15
Target Machine

Metasploitable2
IP Address: 10.0.2.3
Web Application

DVWA
Tools Used

Burp Suite Community Edition
Mozilla Firefox
DVWA
Oracle VirtualBox
Activities Performed
Configured Burp Suite as an intercepting proxy
Configured Firefox proxy settings
Accessed DVWA web application
Intercepted HTTP GET requests
Intercepted HTTP POST login requests
Reviewed Burp HTTP History
Explored SQL Injection module
Explored XSS Reflected module
Collected testing evidence and screenshots
Findings
Finding 1 - HTTP Request Interception
Burp Suite successfully intercepted requests between Firefox and DVWA.

Finding 2 - Authentication Request Analysis
The login request was intercepted and analyzed using Burp Suite.

Finding 3 - Vulnerable Training Modules
DVWA provides intentionally vulnerable modules for security education and testing.

Screenshots Included
DVWA Home Page
DVWA Security Level Configuration
Burp Suite Running
Browser Proxy Configuration
Burp Request Interception
Burp Login Request
Burp HTTP History
SQL Injection Module
XSS Reflected Module
