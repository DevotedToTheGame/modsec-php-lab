
# Layer 7 WAF Defense Against PHP-to-Shell Exploits

# Overview
This lab demonstrates how an OWASP ModSecurity Web Application Firewall (WAF) protects an Apache PHP backend from suspicious HTTP requests.

# Network Topology
The environment uses Containerlab with four nodes:

- Attacker: Alpine Linux (10.0.1.1)
- WAF: NGINX with ModSecurity and OWASP CRS (10.0.1.3)
- PHP Server: Apache with PHP 8.2 (10.0.1.2)
- Switch: Alpine Linux bridge connecting the nodes

# Security Rules
Custom ModSecurity rules are stored in `rules/custom_rules.conf`.

- Rule 10001: Blocks malformed multipart Content-Type headers.
- Rule 10002: Blocks the php_session_upload_progress parameter.
- Rule 10003: Blocks suspicious execution parameters.
- Rule 10004: Blocks suspicious scanner user agents.

# Deployment

Build the custom Docker images:

```
docker build -t custom-php:latest ./images/php
docker build -t custom-waf:latest ./images/modsec
```

Deploy the Containerlab topology:

```
sudo containerlab deploy -t lab.clab.yml
```



