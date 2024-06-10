# Raspberry Pi
With the new MariaDB images, you do not need to use a custom Database Image. MariaDB provides a working Image for ARM64!

Source: https://hub.docker.com/_/mariadb


# Old Stuff
Installation on the RPi is a little different than on the x86. The Database you are using needs to be compatible with your CPU. I recommend using https://hub.docker.com/r/jsurf/rpi-mariadb.

```bash
  db:
    image: jsurf/rpi-mariadb
    container_name: nextcloud_db
    restart: always
    command: --transaction-isolation=READ-COMMITTED --binlog-format=ROW
    environment:
      MYSQL_ROOT_PASSWORD: Ins4neL0n6P4$swOrD_Pl34$e-cHanGeIt!!
      MYSQL_DATABASE: nextcloud
      MYSQL_USER: nextcloud
      MYSQL_PASSWORD: Ins4neL0n6P4$swOrD_Pl34$e-cHanGeIt!!
    volumes:
      - /mnt/storage/cloud/data_db:/var/lib/mysql
    networks:
      - nextcloud_network

```



Problems you might encounter are a 408 HTTP Error. A possible solution for this can be found here. https://blog.samcater.com/fix-workaround-rpi4-docker-libseccomp2-docker-20/