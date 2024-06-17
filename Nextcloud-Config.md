We need to edit the Nextcloud config if it is behinda reverse Proxy.

```bash
sudo nano ./data_nextcloud/config/config.php
```

We need to add out Domain as trusted domain, we need to set https as default scheme etc..

```text
  'trusted_domains' => 
  array (
    0 => '127.0.0.1:8081',
    1 => '<domain>',
  ),
  'trusted_proxies' => ['172.26.0.5'],
  'overwrite.cli.url' => 'https://<domain>',
  'overwritehost' => '<domain>',
  'overwriteprotocol' => 'https',

```
_You can probably set **nextcloud** as trusted proxy_


To get the interal IP of the docker container use this command:
```bash
docker container inspect nextcloud_app | grep -i IPAddress
```

## Default Phone Region
If you want to set your default phone region you add one entry to the nextcloud config.php

```text
'default_phone_region' => 'DE',
```
In this example DE for Germany. [List of Country Codes](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements)

## Maintenance Window
Nextcloud requires a maintenance window where it can run a cron with heavier load
```text
'maintenance_window_start' => 1,
```