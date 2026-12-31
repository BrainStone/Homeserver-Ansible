# Omada Network Application

The `omada` role installs the pinned TP-Link Omada Network Application 6.4.0.57 package on x86_64 Debian or Ubuntu,
along with Java, JSVC, and the required utilities. It configures Omada to use the `mongodb` role's configured bind port
and address; wildcard MongoDB bind addresses (`0.0.0.0` and `::`) are mapped to their IPv4/IPv6 localhost equivalents
for Omada. The default MongoDB bind address and port come from the MongoDB role's defaults, so changing
`mongodb_bind_ip` or `mongodb_bind_port` changes both services; set `omada_mongodb_uri` explicitly to override the
generated connection URI. Binding MongoDB to a non-loopback address or wildcard exposes it to other hosts, so configure
network access and firewall rules accordingly. The managed MongoDB role's WiredTiger cache is limited to 2 GB. The
package is hosted by TP-Link, and its declared MongoDB range includes the MongoDB 8.0 version installed by this
repository. Omada 6.4 release notes require JDK 21 and MongoDB 4.4–8.0; the role uses Debian 13's default Java runtime
there and the OpenJDK 21 headless runtime on other distributions. TP-Link lists Debian 11/12 and Ubuntu
20.04/22.04/24.04 as supported package platforms, so Debian 13 remains a practical rather than vendor-listed target.

The management interface is available through Nginx at `https://omada.brainbox.project-creative.net`, which proxies to
Omada over HTTPS on `127.0.0.1:8043` and uses the repository's Vouch authentication. Vouch permits clients from
configured local networks without Vouch login; Omada's own login is still required. Omada's service listeners are
otherwise left on their package defaults: TCP 8043 and 8088, HTTPS portal TCP 8843, device discovery UDP 27001/29810,
and device management TCP 29811–29817 can remain directly reachable according to the host firewall. The role does not
configure firewall or router rules. Omada 6.4 uses TCP 8044 as its default device firmware-upgrade port; when upgrading
from an earlier release with both management and upgrade ports set to 8043, the controller changes the upgrade port to
8044, so update applicable firewall rules. Omada 6.4 also requires a source version of at least 6.3.0 and no longer
supports devices using the legacy ECSPv1 protocol; verify device firmware compatibility before upgrading. When changing
the Omada package version, update `omada_version`, `omada_package_url`, and `omada_package_checksum` together, back up
the controller and external MongoDB, and set `omada_confirm_upgrade_backup: true` for that run.

The role defers package startup until external MongoDB settings are applied and does not import a package-local database
backup. It refuses to switch an existing internal Omada database to the external MongoDB by default. Back up and migrate
the data first; setting `omada_allow_database_switch: true` explicitly acknowledges that the role will connect to the
configured external database without performing that migration.

Automatic controller backup management is opt-in and defaults to `omada_backup_enabled: false`. When disabled, the role
does not query or change the controller's schedule; an already-enabled schedule remains untouched. To manage it, set
`omada_backup_enabled: true`. This uses the backup-schedule OpenAPI endpoints documented for the pinned Omada 6.3.0.112
release and requires a Client Credentials OpenAPI app with the `Global Other Setting Modify` permission. Provide the app
ID and secret through `omada_backup_api_client_id` and `omada_backup_api_client_secret` (store the secret in Ansible
Vault). The role discovers the controller ID locally unless `omada_backup_api_controller_id` is set, enables backups, and
sets the schedule to daily at 05:00 and selects local-disk storage (`storageType: 2`). The update sends all six documented
occurrence fields with valid in-range values for inactive weekday/month fields, while preserving the configured backup
path, file count, retention, and content settings. The API schema does not specify timezone semantics; verify the
controller's timezone and confirm the resulting run time.
The role does not create an OpenAPI app or choose the local backup path, so configure the destination path in Omada
first. If enabled without credentials, a normal run fails with a clear message; check mode skips OpenAPI calls and
reports that the schedule was not inspected or changed.
Token failures report only the HTTP status and a validated numeric API error code; the response body and token are never
printed. Error code `-44106` means the controller rejected the Client ID or
Client Secret, so verify they belong to the same active Client Credentials app and that its credential has not expired
or been deleted. TP-Link describes `-44106` as an invalid Client ID or Client Secret in its
[community forum](https://community.tp-link.com/en/business/forum/topic/655788); its
[Open API guide](https://www.tp-link.com/ae/support/faq/5416) notes that expired or deleted credentials become invalid.
Schedule update failures report only the HTTP status and a validated numeric API error code. Error `-1001` is reported as
invalid request parameters, not assumed to be a permissions failure; `-30028` means another controller operation, such
as a backup or copy operation, is in progress, so wait for it to finish and retry.
