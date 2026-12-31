# MongoDB

This role installs MongoDB Community Server 8.0 and configures a 2 GB WiredTiger cache. On Debian 13 it uses MongoDB's
Debian 12 (Bookworm) repository because MongoDB 8.0 does not publish a Debian 13 repository. The service binds to the
configured `mongodb_bind_ip` and `mongodb_bind_port` values.

MongoDB 8 requires AVX on x86-64. The homeserver's Intel Xeon X5650 does not provide AVX, so the role installs
`qemu-user` on x86-64 hosts without the `avx` CPU flag and uses QEMU's `max` CPU model to run `mongod`. Hosts with AVX
keep the package's native systemd command; the role removes its QEMU drop-in if the CPU becomes AVX-capable. This
compatibility path is not vendor-supported and is slower than native execution, potentially substantially so. MongoDB
startup failures are reported rather than ignored.

The QEMU override changes only the systemd `ExecStart` command. It uses the same `/usr/bin/mongod`, `/etc/mongod.conf`,
data directory, service user, and MongoDB package as native startup; it does not migrate or replace database files.

The role installs MongoDB Database Tools and places `/var/lib/mongodb/.nobackup` so borgmatic's existing
`exclude_if_present` setting omits MongoDB's live data files. On Brainbox, borgmatic separately streams a logical dump of
all MongoDB databases through `mongodump` while Omada remains running. A live dump from the standalone MongoDB instance
is not guaranteed to be a consistent point-in-time backup; no service is stopped, and a restore has not yet been
verified against an isolated MongoDB instance.
