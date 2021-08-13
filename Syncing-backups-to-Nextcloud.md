The [following link](https://docs.nextcloud.com/server/20/user_manual/en/files/access_webdav.html#creating-webdav-mounts-on-the-linux-command-line) explains how to mount a folder to a webdav url.

You can also curl the backup locally, e.g:

 - `curl --user '***:***' 'https://drive.wakoma.net/remote.php/dav/files/***/2021-08-13_14-25-30/2021-08-13_14-25-30.volumes.tar.gzip' --output /tmp/wp.volumes.tar.gzip`
 - `curl --user '***:***' 'https://drive.wakoma.net/remote.php/dav/files/***/2021-08-13_14-25-30/2021-08-13_14-25-30.mysql.dump.sql.gzip' --output /tmp/wp.mysql.dump.sql.gzip`

# Restore backup

1. Download backup from nextcloud (2 files)
1. Place in desired location, referred to as `<BACKUP_LOCATION>`
1. dc up -d mariadb
1. `gunzip < <BACKUP_LOCATION>/2021-05-05_17-24-16.mysql.dump.sql.gzip | dc exec -T mariadb mysql -u ${MYSQL_USER} -p${MYSQL_PASSWORD} -A -D${MYSQL_DATABASE}`
1. dc run -T --rm -v <BACKUP_LOCATION>/wordpress:/restore_wp wordpress cp -a /restore_wp/. /var/www/html/ # first untar.gzip to directory
1. dc up -d
