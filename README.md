# Arbitrary Code Execution as Root in Wyze Cam Pan v4 Firmware

**Update Wyze Cam Pan v4 (HL_PAN4) cameras to firmware 4.70.8.4471 or later.**

## Impact

Affected firmware runs code from a microSD card at startup without verifying its authenticity or integrity. An attacker with physical access to the camera can execute arbitrary code as root without authentication.

- **Weakness** — [CWE-829](https://cwe.mitre.org/data/definitions/829.html)
- **Severity** — [CVSS v4.0 Base 7.0 (High)](https://www.first.org/cvss/calculator/4.0#CVSS:4.0/AV:P/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N), assessed by the researcher

## Affected and fixed versions

- **Affected** — All public firmware releases before 4.70.8.4471.
- **First fixed release** — 4.70.8.4471.

## Disclosure timeline

- **2026-10-03** — The vulnerability was privately reported to Wyze.
- **2026-10-06** — Wyze acknowledged the report.
- **2026-12-10** — Wyze released [firmware 4.70.8.4471](https://support.wyze.com/hc/en-us/articles/360024852172-Release-Notes-Firmware) to the public.
- **2026-12-21** — Wyze confirmed the affected versions and approved public disclosure.
- **2026-12-23** — This advisory was published and a CVE ID was requested from MITRE.

The CVE ID request is currently pending. I will update this advisory once an ID is assigned.

## Acknowledgments

I appreciate the Wyze Security team's prompt response to my initial report. The team confirmed which firmware versions were affected and worked with me to give users time to update their cameras before disclosure.
