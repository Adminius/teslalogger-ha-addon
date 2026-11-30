# TeslaLogger Home Assistant add-on

This add-on runs the TeslaLogger NET8 service and its PHP admin webserver in one container. MariaDB and Grafana remain separate Home Assistant add-ons.

## Setup

1. Install and start the Home Assistant MariaDB add-on. Create a database named teslalogger and a MariaDB user with permissions to create and manage tables in it.
2. Start the Grafana add-on. The default GRAFANA_HOST is a0d7b954-grafana; change it if your Grafana add-on uses a different repository slug. TeslaLogger expects grafana:3000, so this add-on maps that name to Grafana on the internal Home Assistant network.
3. In the Grafana add-on configuration, add these entries under env_vars so Grafana reads the shared dashboards and plugins:
   ~~~yaml
   - name: GF_PATHS_PROVISIONING
     value: /share/teslalogger/grafana/provisioning
   - name: GF_PATHS_PLUGINS
     value: /share/teslalogger/grafana/plugins
   - name: GF_PLUGINS_PREINSTALL_DISABLED
     value: "true"
   - name: GF_PLUGINS_ALLOW_LOADING_UNSIGNED_PLUGINS
     value: natel-discrete-panel,pr0ps-trackmap-panel,teslalogger-timeline-panel
   ~~~
4. Set the complete DBConnectionstring option for the MariaDB database. The add-on creates the Grafana MySQL data source from this string. The default host is core-mariadb; edit the database name, user, and password to match your MariaDB add-on.
5. On startup, the add-on imports TeslaLogger's sqlschema.sql when the configured database contains no tables. It skips the import if any tables already exist because the upstream SQL dump contains DROP TABLE statements; this protects existing data. If startup reports that tables already exist but TeslaLogger's tables are missing, inspect the database before importing the schema manually.
6. Open the TeslaLogger Admin UI through the add-on's Open Web UI button or its Home Assistant sidebar entry (Ingress). The API remains available to external clients on host port 5010.
7. In TeslaLogger's Admin UI, set the Grafana URL to the browser-reachable URL of your Grafana add-on. The MySQL data source is provisioned automatically with the UID expected by TeslaLogger dashboards.
8. TeslaLogger creates the dashboard provider and MySQL data source files in /share/teslalogger/grafana/provisioning at startup. Restart the Grafana add-on after TeslaLogger has started to load both and the dashboards from /share/teslalogger/grafana/dashboards. Restart Grafana again after changing DBConnectionstring.

The upstream restore UI hardcodes the Docker Compose root account. At startup this add-on patches its MySQL restore command to use the host, port, database, and credentials from `DBConnectionstring`. It also removes explicit `DEFINER` accounts from the SQL dump so imported views use the configured restore user.

Both add-ons access these files through Home Assistant's /share folder. Grafana mounts /share read-only, while its plugin preinstaller tries to write there when GF_PATHS_PLUGINS points at the shared directory. Set GF_PLUGINS_PREINSTALL_DISABLED to true to stop those failed preinstall and update attempts; TeslaLogger's plugins remain readable from the shared folder. TeslaLogger cannot restart the separate Grafana add-on through Docker's socket; after TeslaLogger updates its Grafana plugins, restart Grafana manually from Home Assistant.

Grafana 13 refuses the legacy Angular-based natel-discrete-panel. Dashboards can load, but panels that depend on that plugin may show as unavailable.

Persistent TeslaLogger data, backups, and invoices are stored in this add-on's /config directory.




