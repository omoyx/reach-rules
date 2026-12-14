# Public rule-set artifacts

This repository contains only approved, public rule-set payloads and their source provenance.
It does not contain subscriptions, subscription proxy nodes, private endpoints, credentials,
or the Reach source repository.

The GitHub Pages site serves stable files from `site/current/` and immutable snapshots from
`site/releases/<release-id>/`. Verify payload SHA-256 values against each snapshot's `index.json`.
The Stash override at `site/stash/reach-rules.stoverride` registers the current rule providers
without adding routing rules or proxy data. Secret-free device overrides are published under
`site/stash/` as well; their private arguments stay on the subscribing device. The platform
routing override replaces the base rules with the locked category routing (final MATCH goes
direct) and needs the four-pool groups override enabled alongside it; its owned exceptions
send the Orca relay domains through the general proxy group. The Tailscale
node override joins the current tailnet with interactive sign-in and no keys: peer UDP goes
direct while control plane/DERP dial through the policy group named in its `dialer` argument.
The home SOCKS override adds a TCP-only SOCKS5 proxy named 回家 SOCKS to the main config;
its server address stays in the subscribing device's required `server` argument (port 1080).
Its `dialer` argument names a main-config Tailscale proxy (default Tailscale) to reach the
private SOCKS server explicitly. The home SOCKS Sub-Store node script is published verbatim
at site/stash/home-socks-sub-store.js for URL import into the built-in Sub-Store quick script;
it sets each node's underlying-proxy to 回家 SOCKS and carries no subscription URL or credential.
The Nexitally home override prepends rules for the public
portal and subscription CDN domains to use that SOCKS proxy; it replaces no existing rules.
The platform-routing-copy override is published from the same source as platform-routing
on every deployment, including daily updates. Only its name becomes 平台分流副本; all other
bytes stay identical. Its stable file URL remains available for existing subscribers;
the homepage recommends only the canonical platform routing override for new installs.
