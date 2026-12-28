# Security

Flue stands between your network and your apps. This page says how to report a problem, and what Flue protects and what it does not.

## Report a problem

Report it privately on GitHub: [open a private report](https://github.com/ElmanAASTANOV/flue/security/advisories/new). You need a GitHub account. Please don't put the details of a weakness in a public issue.

Say which version you use (`flue version`), what somebody could do with the problem, and how to make it happen. Leave out real keys and addresses.

[Pi Remote](https://github.com/ElmanAASTANOV/pi-remote) brings Flue along and offers to update it. Repairs reach its users with a new version of the app.

## What to know

- **Rights:** Flue needs no root. It needs the permission `CAP_NET_BIND_SERVICE` for ports below 1024. Pi Remote runs it as a user of its own, `flue`.
- **Certificates:** the key that signs the certificates for names at home is in Flue's state folder, readable only by the user it runs as. The certificate counts only for names that end in `.local`, `.lan`, `.home`, `.internal` or `.home.arpa`, and for no bare addresses.
- **The guide at `/.flue/trust`:** it hands out the certificate, never the key, and only to private addresses. It comes over plain http, so somebody who controls your network could swap it. Use it at home, not in a café.
- **API keys:** Flue keeps only a hash of each. Without https, others in the network can read a key on its way.
- **Forwards:** a `[[forward]]` passes on the whole port. It checks no keys and has no limits.
- **Files:** Flue never shows hidden files or anything outside the folder of a site.
- **It is no firewall.** An app that listens on all network cards can still be reached past Flue.
