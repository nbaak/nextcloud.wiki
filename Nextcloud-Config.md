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


  'overwrite.cli.url' => 'https://<domain>',
  'overwritehost' => '<domain>',
  'overwriteprotocol' => 'https',

```