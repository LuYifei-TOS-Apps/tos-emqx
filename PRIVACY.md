# EMQX for TOS privacy policy

EMQX runs on the NAS. It receives MQTT client identifiers, credentials, topic names, subscriptions and message payloads. The app-data directory holds its local authentication database, dashboard accounts, generated bootstrap credentials, broker metadata, retained messages and any logs or crash dumps. The package maintainer does not receive these records.

The package disables EMQX telemetry. MQTT clients and services that you configure receive the information required to handle your messages, integrations and authentication. Docker Hub receives standard network and image-pull metadata when Docker Engine retrieves the image. Restrict access to the application data and each client account.

Your NAS administrator controls retention, backups and access. Authorized operators can remove broker credentials and retained messages through EMQX and delete retained files and backups when erasing the instance. Contact your NAS administrator for data requests. Omit credentials, client information and message contents from packaging reports.
