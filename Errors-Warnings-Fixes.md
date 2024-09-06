## Fix missing Indicies
If you encounter this message, just run this command:

```bash
docker-compose exec --user www-data nextcloud php occ db:add-missing-indices
``` 

## Scan files

```bash
docker-compose exec -u www-data nextcloud php occ files:scan --all
```

## Bruteforce Reset

It can happen that one of your devices is not configured the right way and you accidently dos your system.
```bash
docker-compose exec -u www-data nextcloud php occ security:bruteforce:reset <ip>
```

## Error verifying server setup
_Error verifying server setup / Fehler beim Überprüfen der Servereinrichtung_

There might not be a problem at all, the issue can be that the server performs an operation which takes longer than the webservers timeout limits. The solution for me on nginx was to edit the nginx.conf.

```bash
sudo nano /etc/nginx/nginx.conf
```

```
http {
    ...
    proxy_read_timeout 1800;
    proxy_connect_timeout 1800;
    proxy_send_timeout 1800;
    send_timeout 1800;
    ...
}
``` 

Source: https://help.nextcloud.com/t/fehler-beim-uberprufen-der-servereinrichtung-nach-update-28-0-6-29-0-1/194074/5
