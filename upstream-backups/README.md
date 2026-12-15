# Upstream Git backups
- esp32-s3-adblock.bundle: https://github.com/denzilrdz/esp32-s3-adblock
- esphole.bundle: https://github.com/aguilerasmiguel/esphole

Each bundle contains all advertised branches, tags and commit history at the time of backup.
Restore either one with git clone <bundle-file> <directory>.
The root main branch is the customized ESP firmware; the esphole branch is the alternate implementation.
The original GitHub Actions definitions are retained under docs/upstream-ci but not enabled.
Firmware flash dumps, machine configuration and credentials are not included.
Original MIT licenses and author history are preserved.
