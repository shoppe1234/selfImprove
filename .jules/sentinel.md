## 2024-03-15 - [CRITICAL] Bash Hook Command Evasion
**Vulnerability:** The dangerous command blocker hook (`hooks/block-dangerous.sh`) used simplistic regular expressions to block `rm -rf` and `chmod 777`. This allowed for trivial bypasses, such as `rm /* -rf` (flags at the end) or `chmod 0777 /etc` or `chmod a+rwx /etc`.
**Learning:** Security hooks that parse command strings using regex must account for all possible syntax variations (e.g., flag placement, octal vs. symbolic representations of permissions, leading zeros).
**Prevention:** Use robust, non-anchored regular expressions that capture different ordering of arguments and equivalent representations of dangerous values. Test regexes extensively with a variety of bypass attempts.
