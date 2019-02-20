## Download and install a fresh copy of WordPress
* Get WP-CLI (if you don’t already have it)  http://wp-cli.org/
(for the following, substitute site specifics instead of content in {  })
* Create a new database through mysql
`mysql -u {root} -p`
`{enter password}`
`CREATE DATABASE {database_name};`
`exit`
* Run the following commands to install WP core 
`wp core download`
`wp core config --dbname={database_name} --dbuser={root} --dbpass={rootpassword}`
`wp core install --url={http://www.siteurl.dev} --title={sitetitlenospaces} --admin_user={admin} --admin_password={vision} --admin_email={tech@visionpointmarketing.com}`
* Replace the default database with the one in the repo
(make sure you named it the same)

`wp db drop -y`
`wp db import {path/to/db.sql}`
* Update url in database using these SQL Queries: 

`use {database_name}`
`UPDATE wp_options SET option_value = replace(option_value, '{http://www.oldurl}', '{http://www.newurl}') WHERE option_name = 'home' OR option_name = 'siteurl';`
`UPDATE wp_posts SET guid = replace(guid, '{http://www.oldurl}', '{http://www.newurl}');`
`UPDATE wp_posts SET post_content = replace(post_content, '{http://www.oldurl}', '{http://www.newurl}');`
`UPDATE wp_postmeta SET meta_value = replace(meta_value,'{http://www.oldurl}', '{http://www.newurl}');`

https://wpbeaches.com/updating-wordpress-mysql-database-after-moving-to-a-new-url/
http://www.onextrapixel.com/2010/01/30/13-useful-wordpress-sql-queries-you-wish-you-knew-earlier/
* Go to Settings - Permalinks in dashboard and select Post Name



* May need to enable mod_rewrite:
https://kyup.com/tutorials/set-mod_rewrite/


May need to modify /etc/apache2/apache.conf:
Scroll down to <Directory /var/www/>
Change AllowOverride to All
