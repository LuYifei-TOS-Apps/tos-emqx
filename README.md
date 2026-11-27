# EMQX for TOS 7

This package runs EMQX 6.3.3 as a single-node MQTT broker. The included Community License permits internal single-node use under the vendor's terms. [EMQX licensing](https://docs.emqx.com/en/emqx/latest/get-started/deploy/license.html)

1. Install the package for your NAS architecture and start it in App Center.
2. Open a Docker Manager terminal for the `emqx` service. The file `/opt/emqx/data/.tos-dashboard-password` contains the initial password for the dashboard user `admin`. The file `/opt/emqx/data/.tos-mqtt-password` contains the initial password for the MQTT user `tosmqtt`.
3. Open the dashboard at `http://NAS-IP:19283` or use the App Center entry. Connect MQTT clients to the NAS on port `19273` with the MQTT credentials. Publish a test message to a topic and subscribe to it to check the connection.
4. Create credentials for your clients in the built-in authentication database and give them only the topic permissions they need. If you change a password through the dashboard, use the new password on subsequent connections.

Use these endpoints on a trusted private network. Configure encrypted transport before making either endpoint reachable over an untrusted network. The data directory contains the broker database, retained messages, bootstrap credentials and node cookie. The separate logs directory holds log files when file logging is enabled and can hold crash dumps. Back up required state before uninstalling or upgrading.

[Privacy policy](PRIVACY.md) · [Official image](https://hub.docker.com/r/emqx/emqx) · [Upstream source and license](https://github.com/emqx/emqx)
