## 2024-05-18 - [Block-Dangerous Command Chaining Bypass]
**Vulnerability:** Bash regex patterns matching strictly on string-ends (e.g. `[[:space:]]/[[:space:]]*$`) can easily be bypassed by attackers chaining benign commands using standard bash control operators (`;`, `&&`, `||`, `|`, `&`), allowing potentially catastrophic command execution such as `rm -rf /; echo bypass`.
**Learning:** Security validation relying on regex pattern matching for shell commands must always account for Bash command delimiters rather than strictly relying on start (`^`) or end (`$`) string boundary markers.
**Prevention:** Instead of asserting end-of-string (`$`), use a capture group encompassing all relevant delimiters: `([[:space:]]|;|\$|&|\||$)`.
