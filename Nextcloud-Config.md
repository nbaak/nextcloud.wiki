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

To get the interal IP of the docker container use this command:
```bash
docker container inspect nextcloud_app | grep -i IPAddress
```