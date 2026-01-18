---
"mucho": patch
---

Fix VERSION_REGEX to use greedy quantifier for patch version parsing. Previously, versions like "0.4.11" were incorrectly parsed as "0.4.1" due to non-greedy matching, causing false "update available" warnings.
