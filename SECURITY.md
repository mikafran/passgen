# Security policy

## Design and threat model

- Passwords are generated in the browser with `crypto.getRandomValues`. Character sampling rejects byte values that would bias the distribution. Candidate passwords missing any selected class are discarded.
- The displayed entropy describes the generator's search space. Account security also depends on uniqueness, the receiving service, and protection of the password after creation.
- The app holds the result in page memory and copies it only when requested. It makes no network requests and uses no persistent storage. The operating system or other software may retain clipboard contents.
- Use a trusted copy of the file and a trusted browser and device. Scripts with access to the page, malicious extensions, or device malware can read the displayed value.
- Use a distinct password for each account, save it in a trusted password manager, and enable multi-factor authentication where available. Replace a suspected compromised password promptly. Follow current NIST guidance on compromise-triggered changes. [ENISA guidance](https://www.enisa.europa.eu/sites/default/files/all_files/ENISA%20guidelines%20for%20passwords.pdf) · [NIST guidance](https://pages.nist.gov/800-63-4/sp800-63b.html)

## Reporting a vulnerability

Contact the repository maintainer privately. Include the affected commit, browser and OS, reproduction steps using dummy data, and the potential impact. Keep real passwords, clipboard contents, and other secrets out of reports.
