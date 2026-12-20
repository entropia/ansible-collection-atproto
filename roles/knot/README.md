# knot

Runs a [Tangled](https://tangled.org) knot (knot2) from the prebuilt
`atcr.io/tangled.org/knot` image. atcr.io only serves logged in clients, so the
host needs a `docker login atcr.io` with an atproto handle and app password.

`knot_server_hostname`, `knot_server_owner` (the owner account's DID),
`knot_contact_email` and `knot_master_key` (base64 of at least 32 random bytes)
are required. The master key is the rotation key of every repo DID on the knot:
losing it loses control of them. Anything else goes into `knot_container_env`,
by the `KNOT_*` environment variable names in upstream's `knot2/example.toml`.
After deploying, register the knot at `<appview>/settings/knots`.

A knot that ran the old Go knot has to be migrated with `knot-migrate` first,
see upstream's [migration guide](https://tangled.org/docs/upgrading/knot-2/).
