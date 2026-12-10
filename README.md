# Backrest for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Backrest](https://github.com/garethgeorge/backrest)
— a web UI and scheduler for restic backups —
for TerraMaster NAS devices running TOS 7.0+.

Single container with no external database;
restic is included in the image. Configuration,
data, files to back up (`userdata/`) and local
repositories stay in the app data folder; only
`userdata/` files and remote repositories (S3,
B2, SFTP, rclone) can be backed up, not the
whole NAS. No fixed credential is packaged:
create the account immediately after installing,
because the first visitor could claim the setup.
Packaged from the author's official Docker Hub
image, `garethgeorge/backrest:v1.14.1`
(amd64 + arm64).

## License

Backrest is released under the **GPL-3.0**
license; see `upstream-LICENSE.txt`.

## First run

WARNING: the web interface is plain HTTP, so use
it only on a trusted LAN and never expose it to
the internet. The first download is about 84 MB.

## Package contents

The submitted package
(`backrest-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `backrest-fe2131art.lang`
and `backrest-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
