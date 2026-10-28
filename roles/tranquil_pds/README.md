# tranquil_pds

Runs [Tranquil PDS](https://tangled.org/tranquil.farm/tranquil-pds), an atproto
PDS written in Rust, from the prebuilt
`registry.cove.town/tranquil.farm/tranquil-pds` image, with PostgreSQL for
repositories and the filesystem for blobs.

`tranquil_pds_hostname`, `tranquil_pds_db_host`, `tranquil_pds_db_password`,
`tranquil_pds_jwt_secret`, `tranquil_pds_dpop_secret` and
`tranquil_pds_master_key` are required, the last three at least 32 characters
long. Anything else goes into `tranquil_pds_container_env`, by the environment
variable names in upstream's `example.toml`. With invite codes required, the
first one is in the logs after the first start.
