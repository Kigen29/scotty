---
"scotty": patch
---

Upgrade react-router-dom from 6.30 to 7.18.7 to close high-severity React Router advisories (open redirects via backslash and tab characters, a ReDoS in route matching, and an SSR constructor-injection issue). No v6 release is patched. Scotty's routes and links are all absolute, so navigation behaves the same.
