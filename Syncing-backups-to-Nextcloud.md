The [following link](https://docs.nextcloud.com/server/13.0.0/user_manual/files/access_webdav.html#creating-webdav-mounts-on-the-linux-command-line) explains how to mount a folder to a webdav url.

# Restore backup

1. Download backup from nextcloud (2 files)
1. Place in desired location, referred to as `<BACKUP_LOCATION>`
1. dc up -d mariadb
1. `gunzip < <BACKUP_LOCATION>/2021-05-05_17-24-16.mysql.dump.sql.gzip | dc exec -T mariadb mysql -u ${MYSQL_USER} -p${MYSQL_PASSWORD} -A -D${MYSQL_DATABASE}`
1. dc run -T --rm -v <BACKUP_LOCATION>/wordpress:/restore_wp wordpress cp -a /restore_wp/. /var/www/html/ # first untar.gzip to directory
1. dc up -d
