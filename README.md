<p align="center">
  <a href="https://ag.tavardt.com/uk/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# DMARC, SPF & DKIM Auditor (NCSC Mail Check)

[![CI](https://github.com/TAVARDT-UK/dmarc-spf-ncsc-mailcheck-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-UK/dmarc-spf-ncsc-mailcheck-auditor/actions/workflows/ci.yml)
[![TAVARDT Web Diagnostics](https://img.shields.io/badge/TAVARDT-Web%20Diagnostics-1e00ff.svg)](https://tools.tavardt.com/uk/dmarc-checker/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

NCSC Mail Check email security guidance (DMARC p=reject, SPF -all, DKIM) and UK GDPR anti-phishing safeguards.

***

## 1. Technical & Anti-Spoofing Scope

Audits `v=DMARC1` (`p=reject`/`quarantine`/`rua`), `v=spf1` (`-all`), and public `DKIM` keys over DNS-over-HTTPS with zero external dependencies.

***

## 2. Quick Start (Zero-Dependency CLI)

```bash
python guardian.py your-domain.co.uk
python guardian.py your-domain.co.uk --selector google --markdown --strict
```

```text
============================================================================
  TAVARDT: DMARC, SPF & DKIM Auditor (NCSC Mail Check)
============================================================================
  Domain: your-domain.co.uk
  Score:  [####################] 100/100 (Grade A+)
  Status: PROTECTED (>= 80)
============================================================================
```

***

## 3. GitHub Actions Automation (CI/CD)

```yaml
name: DMARC & SPF Audit
on: [push, pull_request]

jobs:
  email-auth:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-UK/dmarc-spf-ncsc-mailcheck-auditor@v1
        with:
          target: your-domain.co.uk
          selector: "google"
          strict: "true"
          format: "markdown"
```

***

## 4. Automated Tests

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Frequently Asked Questions (Legal & Technical FAQ)

### 1. How does this align with UK NCSC Mail Check guidance?

NCSC Mail Check recommends moving from `p=none` to `p=reject` with `rua=` reporting, strict SPF (`-all`), and active DKIM signing.

### 2. Why is `+all` in SPF flagged as critical?

`+all` authorises every host on the Internet to spoof your `.co.uk` domain.

### 3. Are any external Python packages required?

No. DNS lookups run over HTTPS using Python standard library only.

### 4. How do I specify custom DKIM selectors?

Use `--selector google`, `--selector selector1`, or your ESP selector name.

### 5. How can UK teams monitor domain posture in CI/CD?

Run the GitHub Action with `strict: "true"` on scheduled or deployment workflows.

***

## Useful Links

* **Free Web Checker:** https://tools.tavardt.com/uk/dmarc-checker/
* **Corporate Portal:** https://ag.tavardt.com/uk/
* **Technical Contact:** https://ag.tavardt.com/uk/contact/

***

## Licence

Distributed under the MIT Licence. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
