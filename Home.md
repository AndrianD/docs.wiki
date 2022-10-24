# Kara Project
This is one of my first bolg. I decide to make it an headless website.

# System requirements
- Docker
- Docker desktop
- Git
- Mkcerts **(<u>installed globally</u>)**

# Getting started

- First you have to clone the project
- Add those entries to your hosts file (`/etc/hosts`)
```
127.0.0.1 api.kara.local
127.0.0.1 front.kara.local
127.0.0.1 pma.kara.local
127.0.0.1 traefik.kara.local
```

Now run: 
```
bin/build
```
After that you can run
```
bin/start
```

# Backend
The project is made under wordpress so feel free to make changes in the back folder.

## Tweaks
After deploying the project with Docker:
- Go to the url `https://api.kara.local/` and install the project as a new wordpress project. (you will do it once, don't worry!)
- Next, go to your admin dashboard and import the file located in `api/backup/karaback.WordPress.2020-07-13.xml` or `api/backup/dbwp.sql` according to your needs.

![import](https://images2.imgbox.com/c3/c5/18kIlIaS_o.jpg)

**Follow <u>[this link](https://wordpress.org/support/article/importing-content/#wordpress)</u>** for explanation.

> Production website: You should copy those backups file and replace the domain inside the file (actually `https://api.kara.local`) to your DOMAIN_NAME to update links.

- You should go to themes and activate the default "kara" theme. Feel free to remove the other themes.

![theme](https://images2.imgbox.com/ca/a4/36B2F1az_o.jpg)

- Now you must change the permalinks from `simple` to something else, and then save. This is made to force wordpress to update theme's link. Otherwise the configuration for `api` endpoint will not work.

![permalinks](https://images2.imgbox.com/7f/e7/GVEUvear_o.jpg)

## Back Development
The folder `wp-content/themes` is in-sync as a volume into **Docker**

As described in <u>[this link](https://dev.to/dailydevtips1/develop-a-local-wordpress-theme-using-docker-24c5)</u> you can do the same if you want to sync other folder into Docker.

> Remarks: Don't sync the whole `wp-content` folder at once as it will override the existing one provided by the `wp_data` volume and the website will not launch.

Since I'm not really fan of the basic wordpress endpoint `wp-json`, i decided to change it to ` api`. So from now all the endpoints should start with `api`.

For example:
```
https://your.domain.com/api/wp/w2/posts 
``` 
See <u>[this link](https://buddydev.com/modifying-api-base-url-prefix-for-wp-rest-api-plugin/)</u> for better explanation.

## Back resources links
- [How to use WordPress with Docker to build a website](https://bitskingdom.com/blog/easier-and-faster-how-to-use-wordpress-with-docker-to-build-a-website/)

