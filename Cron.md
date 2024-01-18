# Cronjob
It is recommended to setup a cronjob!

To Edit the Crontab on your system use the following command:

```bash
crontab -e
```

Select the editor you want, I use nano.

You will execute the cronjob with the user you are currently using! (be careful with sudo!).

## Webcron
To setup a webcron select **Webcron** under **Basic Settings** in the Nextcloud Administrator Panel. We also have to register a cronjob on our system.

```bash
*/5 * *   *   *     <path to your nextcloud>/webcron.sh
```

## Cron (Recommended)
```bash
*/5 * *   *   *     <path to your nextcloud>/cron.sh
```
