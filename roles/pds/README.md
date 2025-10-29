# `entropia.atproto.pds`

Role for deploying a Personal Data Server (short PDS), using the official
container image.

## Requirements


## Role Variables

| Variable | Description | Default | Content |
| :-- | :-- | :-- | :-- |
| pds_hostname | Server hostname | | Domain name |
| pds_admin_password | Administrator password | | 16 hexadecimal characters |
| pds_jwt_secret | JWT Secret | | 16 hexadecimal characters |
| pds_plc_rotation_key | Rotation key | | secp256k1 key in hex encoding |
| pds_smtp_url | SMTP Url | | `smtp://atproto%40example.com:example_pw@smtpserver.example.com:465/` |
| pds_email_from_address | Syste email sender adress |  | admin@example.com |  
| pds_data_path | Path to persist data | '/opt/pds' | '/example/storage/path' |
| pds_upload_limit | Maximum upload file size | '52428800' (50MiB) | Number of bytes |
| pds_user | Linux user to run as | pds | Name of user |

### pds_plc_rotation_key generation

```bash
openssl ecparam --name='secp256k1' --genkey --noout --outform DER | tail --byte=+8 | head --bytes=32 | xxd --plain --cols 32
```

## Dependencies

- Docker

## Example Playbook

Including an example of how to use your role (for instance, with variables
passed in as parameters) is always nice for users too:

```yaml
---
- hosts: "pds.example.org"
  roles:
    - role: "entropia.atproto.pds"
      vars:
        pds_hostname: "pds.example.org"

        # Required! Generate your own using the commands, and encrypt them using ansible-vault or sops.
        # `openssl rand --hex 16`
        # pds_admin_password: "0123456789abcdef" 
        # `openssl rand --hex 16`
        # pds_jwt_secret: "0123456789abcdef"
        # `openssl ecparam --name='secp256k1' --genkey --noout --outform DER | tail --byte=+8 | head --bytes=32 | xxd --plain --cols 32`
        # pds_plc_rotation_key: "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"

        # Remember to url encode values like `user` and `pass` before inserting them
        pds_smtp_url: "smtps://<user>:<pass>@<smtp server>:<port>"
        pds_email_from_address: "pds@example.org"
```

## Author Information

- madonius
- jcgruenhage
