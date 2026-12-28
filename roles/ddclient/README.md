# ddclient

This role installs ddclient, manages its complete provider configuration, and ensures the service is enabled and
running. It refreshes every `1m` by default; set `ddclient_refresh_interval` to another positive interval, such as `5m`
or `300` seconds, to change that.

At least one provider must be configured in `ddclient_providers`. The role validates this before installing the package
or changing files, so an empty/default configuration cannot replace a working server configuration or start ddclient
without provider settings. `ddclient_global_options` configures options shared across providers and defaults to SSL
updates with web-based IPv4 detection. The role leaves `web` and `web-skip` unset so ddclient can use its own defaults.
`web-skip` is a marker in the IP-check page response: ddclient ignores IP addresses before the marker and uses the
address after it. It is not a DNS provider setting.

Example inventory configuration:

```yaml
ddclient_global_options:
  ssl: 'yes'
  syslog: 'yes'
  use: web

ddclient_providers:
  - protocol: dyndns2
    server: members.dyndns.org
    login: "{{ vault_ddclient_login }}"
    password: "{{ vault_ddclient_password }}"
    hosts:
      - home.example.net
    options:
      wildcard: 'no'
```

Each provider requires `protocol`, `login`, `password`, and a non-empty `hosts` list. `server` is optional when the
protocol has a built-in server. Use `options` for additional provider-specific directives such as `zone` or `ttl`.
Values are automatically formatted for ddclient; supply the actual value without extra ddclient quotes. Each provider's
directives are scoped to its own hosts. Passwords must not contain newlines.

Before applying the role to an existing installation, copy its provider settings into inventory variables (and its
credentials into Vault). The managed configuration replaces the existing file; the old raw `ddclient_config` variable is
no longer used.

Store credentials in Ansible Vault. The generated configuration is owned by root with mode `0600`, and Ansible
suppresses the configuration task's output and diff. The role changes only `run_daemon` and `daemon_interval` in
`/etc/default/ddclient`, preserving unrelated daemon settings.
