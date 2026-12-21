# Omada Network Application

The `omada` role installs the pinned TP-Link Omada Network Application 6.3.0.112 package on x86_64 Debian or Ubuntu,
along with Java, JSVC, and the required utilities. It configures Omada to use the `mongodb` role's configured bind port
and address; wildcard MongoDB bind addresses (`0.0.0.0` and `::`) are mapped to their IPv4/IPv6 localhost equivalents
for Omada. The default MongoDB bind address and port come from the MongoDB role's defaults, so changing
`mongodb_bind_ip` or `mongodb_bind_port` changes both services; set `omada_mongodb_uri` explicitly to override the
generated connection URI. Binding MongoDB to a non-loopback address or wildcard exposes it to other hosts, so configure
network access and firewall rules accordingly. The managed MongoDB role's WiredTiger cache is limited to 2 GB. The
package is hosted by TP-Link, and its declared MongoDB range includes the MongoDB 8.0 version installed by this
repository. On Debian 13, the role uses the default Java 21 runtime, which provides the Java 17 runtime capability
required by the package; TP-Link lists Debian 11/12 and Ubuntu 20.04/22.04/24.04 as supported package platforms, so
Debian 13 remains a practical rather than vendor-listed target.

The management interface is available through Nginx at `https://omada.brainbox.project-creative.net`, which proxies to
Omada over HTTPS on `127.0.0.1:8043` and uses the repository's Vouch authentication. Vouch permits clients from
configured local networks without Vouch login; Omada's own login is still required. Omada's service listeners are
otherwise left on their package defaults: TCP 8043 and 8088, HTTPS portal TCP 8843, device discovery UDP 27001/29810,
and device management TCP 29811–29817 can remain directly reachable according to the host firewall. The role does not
configure firewall or router rules. In Omada 6.2, device firmware upgrades use management TCP 8043, so the role does not
restrict that listener to localhost. When changing the Omada package version, update `omada_version`,
`omada_package_url`, and `omada_package_checksum` together, back up the controller and external MongoDB, and set
`omada_confirm_upgrade_backup: true` for that run.

The role defers package startup until external MongoDB settings are applied and does not import a package-local database
backup. It refuses to switch an existing internal Omada database to the external MongoDB by default. Back up and migrate
the data first; setting `omada_allow_database_switch: true` explicitly acknowledges that the role will connect to the
configured external database without performing that migration.

Automatic controller backups are enabled by default with `omada_backup_enabled: true`, using the backup-schedule OpenAPI
endpoints documented for the pinned Omada 6.3.0.112 release. After Omada is initialized, configure a Client Credentials
OpenAPI app with the `Global Other Setting Modify` permission, then provide its ID and secret through
`omada_backup_api_client_id` and `omada_backup_api_client_secret` (store the secret in Ansible Vault). The role
discovers the controller ID locally unless `omada_backup_api_controller_id` is set, and toggles only the enabled state
so the controller's existing frequency, storage, retention, and content settings are preserved. Set
`omada_backup_enabled: false` to disable the schedule. The role does not create an OpenAPI app or choose
schedule/storage settings, so configure those in Omada first. Check mode skips OpenAPI calls and reports that the
schedule was not inspected or changed.
