# Public rule-set artifacts

This repository contains only approved, public rule-set payloads and their source provenance.
It does not contain subscriptions, proxy nodes, credentials, or the Reach source repository.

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
The Tailscale probe and status tiles are read-only: they query the local control API and show only state words.
