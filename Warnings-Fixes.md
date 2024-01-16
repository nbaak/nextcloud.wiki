## Fix missing Indicies
If you encounter this message, just run this command:

```bash
docker-compose exec --user www-data nextcloud php occ db:add-missing-indices
``` 

## Scan files

```bash
docker-compose exec -u www-data nextcloud php occ files:scan --all
```