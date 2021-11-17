Welcome to the Métasanté wiki!

# Table of Contents
1. [Development environment](#development-environment)

   1.1 [Architecture](#architecture)

   1.2 [Git reminders](#git-reminders)

   1.3 [Deployment](#deployment)

2. [Server](#server)

   2.1 [Infomaniak](#infomaniak)
  
   2.2 [SSH connection](#ssh-connection)

   2.3 [Access Wordpress database](#access-wordpress-database)


3. [Survey deployment](#survey-deployment)

   2.1 [Enable survey](#enable-survey)

   2.2 [Upload survey picture](#upload-survey-picture)

4. [New study group](#new-study-group)

5. [REDCap API](#redcap-api)
 
6. [redcap-wordpress plugin](#redcap-wordpress-plugin)

7. [Wordpress plugins](#wordpress-plugins)

    7.1 [Installed Wordpress plugins](#installed-wordpress-plugins)
    
    7.2 [Upgrade Wordpress plugins](#upgrade-wordpress-and-plugins)
    
    7.3 [Install plugin](#install-plugin)
    
    7.4 [Uninstall plugin](#uninstall-plugin)
    

8. [External modules](#external-modules)
   
   8.1 [redcap-geocoding](#redcap-geocoding)
 
   8.2 [save-and-return-later-without-return-code](#save-and-return-later-without-return-code)
   
9. [Unlock IP address](#unlock-ip-address)

## Development environment

### Architecture 

As shown in the [_Architecture_](https://github.com/romanoe/metasante.docs/wiki#architecture) paragraph, Métasanté platform is composed by 

* WordPress in the frontend<sup>1</sup> (PHP) 
* REDCap in the backend<sup>1</sup> (PHP)

Most of the frontend can be modified via the WordPress platform. However, **redcap-wordpress** plugin or other REDCap plugins need some local development. 

> <sup>1</sup>_Abuse of language. These two technologies can't be defined as _frontend_ and _backend_ since both technologies have their own frontend and backend. For the sake of simplicity, I will call them in this way because the Métasanté platform is where users answer the questions, and the REDcap platform is where the data is stored_

Métasanté WordPress infrastructure is based on [Bedrock](https://roots.io/bedrock/), a WordPress boilerplate with modern development tools, easier configuration, and an improved folder structure which helps maintain a better Git repository. In fact, Métasanté changes are all tracked with Git!

### Git reminders 
All changes need to be versioned and git should do the job but... you need to know git to make it work! 
Most of the time, the following commands will work<sup>2</sup> :
 
* `git add .`
* `git commit -m 'message'`
* `git push origin master` 

> <sup>2</sup> _If you only have the master branch and you love living on the line_ :skull: 

However, Métasanté has two main branches: 

* **develop** : the development environment 
* **master** : the production environment 

> To see local branches, run this command: `git branch` 

Before deploying to production, you should always test your changes on the **develop** branch and then push them to the **master** branch. But how to do that? 

### Deployment 
* Go to **develop** branch `git checkout develop`
* Do your changes
* Stage and commit your changes

     1. Stage your changes:  `git add .` <sup>3</sup>
 
     2. Commit your changes `git commit -m 'message'`

     3. Push your changes on branch **develop**: `git push origin develop`

* Go to **master** branch `git checkout master`

* Pull **develop** changes `git pull origin develop`

Now your local branch **master** is up to date and it's time to push in production. To do so: 

* `git push origin master` 

Connect to the server via SSH as shown in [Server](#ssh-connection) chapter. 

* Go to *metasante* folder `cd metasante`
* Pull changes `git pull origin master`

### Métasanté
1. Go to metasante.local 
`cd /var/www/metasante.local`
2. Open the folder with Atom (or other code editors) `atom .`

### REDCap
1. Go to redcap.local 
`cd /var/www/redcap.local`
2. Open the folder with Atom (or other code editors) `atom .`

## Server
### Infomaniak

Métasanté platform is hosted in a managed Infomaniak server where you can manage the domain name (metasante.ch), the email (stephane.joost@metasante.ch) and the hosting server. 

* Link: [manager.infomaniak.com](https://manager.infomaniak.com)

#### SSH connection
You will need to access the server to be able to commit changes to the redcap-WordPress plugin and other custom PHP changes. To connect to the server, do the following: 

![SSH connection](https://github.com/Metasante/metasante.docs/blob/master/gif/ssh_connection.gif) 


#### Access WordPress database
WordPress has its own database and can be accessed as follow: 

![Access db - Infomaniak](https://github.com/Metasante/metasante.docs/blob/master/gif/access-wp-database.gif)


You can access the local database with the following commands: 

`mysql -u root -p` 

and enter the password. 

Useful commands: 
* `show databases;`
* `use metasante_wp;`
* `show tables; `
* Restore database `mysql -u root -p metasante_wp < [filename].sql`




Mysql documentation : [https://dev.mysql.com/doc/](https://dev.mysql.com/doc/) 

## Survey deployment
A researcher should have contacted you for deploying a new survey. 
### Enable survey

First of all, enable the new survey and change the following instrument properties: 

![Instrument properties](https://github.com/Metasante/metasante.docs/blob/master/gif/instrument_properties.gif)


### Upload survey picture
Choose the survey picture and name it like the survey name. For example:

* Mon sommeil: mon_sommeil.jpg
* Ma santé : ma_sant.jpg

Upload the picture to `/var/www/metasante.local/web/app/plugins/redcap-wordpress/assets/img`

**Commit changes:**
1. Go to metasante.local `cd /var/www/metasante.local/`
2. Go to master branch `git checkout master`
3. Add new picture to staging environment `git add web/app/plugins/redcap-wordpress/assets/img/new_image.jpg`
4. Commit new changes `git commit -m 'new image'`
5. Push new changes to master branch `git push origin master`

**Pull changes from the server:**
1. Connect to the server via [SSH](#ssh-connection)
2. Go to metasante folder `cd metasante`
3. Pull changes `git pull origin master`

The new survey with the new image should now appear!

## New study group
As shown in [Reseacher documentation](https://github.com/romanoe/metasante.docs/wiki/Researcher-documentation#study-group), you may want to add new study groups (called Arms in REDcap) to the Métasanté project. By far, four study groups exist:

* Tests Métasanté
* Plaines-de-Loups
* Yverdon-les-Bains
* Effets du bruit

Each group has its own surveys, and you can enable any survey to any study group you want. For further information about the creation of a new study group in REDCap, please refer to the [Study group](https://github.com/romanoe/metasante.docs/wiki/Researcher-documentation#study-group) chapter in the Researcher documentation. 

To allow users to choose the study, you need to add the study group to the dropdown menu in the registration form of Métasanté platform as follow: 

![New study group](https://github.com/Metasante/metasante.docs/blob/master/gif/new_study_group.gif)

You will need to apply changes also to the **redcap-wordpress** by adding a case in the [*getArm()*](https://github.com/romanoe/metasante.local/blob/bbe5c11b412d7b2dea30c35108342c1856ef6659/web/app/plugins/redcap-wordpress/includes/redcap_api.php#L548) function.  

For example, if you added a Test1 group, you will need to add the following line to the switch of the [*getArm()*](https://github.com/romanoe/metasante.local/blob/bbe5c11b412d7b2dea30c35108342c1856ef6659/web/app/plugins/redcap-wordpress/includes/redcap_api.php#L548) function with the corresponding number that has been previously set in REDCap: 

```php

...
       switch ($etude) {

            case 'Tests Métasanté':
                    $arm = '1';
                    break;
            case 'Plaines-du-Loup':
                    $arm = '2';
                    break;
            case 'Effets du bruit':
                    $arm = '3';
                    break;
            case 'Yverdon-les-Bains':
                    $arm = '4';
                    break;
            case 'Test1':
                    $arm = '5';
                    break; 
    }
...

```
## REDCap API
The REDCap API allows accessing surveys' data and metadata and it's the core software intermediary which allows Métasanté platform and REDCap to talk to each other. The *redcap-wordpress-plugin* has been developed to basically make REST calls to the REDCap project from a Wordpress website. 

For further info: [https://education.arcus.chop.edu/redcap-api/](https://education.arcus.chop.edu/redcap-api/)

## Redcap-wordpress plugin
A PHP plugin to interface between REDCap (redcap.unisante.ch) and Métasanté (metasante.ch). You can find the local plugin in /var/www/metasante.local/web/app/plugins/redcap-wordpress and in [metasante.local](https://github.com/romanoe/metasante.local/tree/master/web/app/plugins/redcap-wordpress).

The tree structure of the plugin is the following: 

```
├── assets  
│   ├── bootstrap-3.3.7-dist //BOOTSTRAP LIBRARY 
│   │   ├── css
│   │   │   ├── bootstrap.css
│   │   │   ├── bootstrap.css.map
│   │   │   ├── bootstrap.min.css
│   │   │   ├── bootstrap.min.css.map
│   │   │   ├── bootstrap-theme.css
│   │   │   ├── bootstrap-theme.css.map
│   │   │   ├── bootstrap-theme.min.css
│   │   │   └── bootstrap-theme.min.css.map
│   │   ├── fonts
│   │   │   ├── glyphicons-halflings-regular.eot
│   │   │   ├── glyphicons-halflings-regular.svg
│   │   │   ├── glyphicons-halflings-regular.ttf
│   │   │   ├── glyphicons-halflings-regular.woff
│   │   │   └── glyphicons-halflings-regular.woff2
│   │   └── js
│   │       ├── bootstrap.js
│   │       ├── bootstrap.min.js
│   │       └── npm.js
│   ├── css // STYLES APPLIED TO THE PLUGIN
│   │   ├── card_instrument.scss
│   │   ├── iframe.css
│   │   ├── instruments.css
│   │   └── terms_of_service.css
│   ├── HTML // NOT USED IN THE PLUGIN BUT USEFUL TO MAKE NEW HTML
│   │   ├── carte.html
│   │   ├── terms_of_service_boostrap.html
│   │   ├── terms_of_service.html
│   │   └── terms_of_service_rounded.html
│   ├── img // FOLDER CONTAINING THE SURVEY IMAGES
│   │   ├── loader.gif
│   │   ├── ma_taille_et_mon_poids.jpg
│   │   ├── mes_donnes_personnelles.jpg
│   │   ├── mon_activit_physique.jpg
│   │   ├── mon_activit_principale.jpg
│   │   ├── mon_adresse.jpg
│   │   ├── mon_quartier.jpg
│   │   ├── mon_sommeil.jpg
│   │   └── sant_perue.jpg
│   └── js // FOLDER WHERE YOU STORE THE JAVASCRIPT FILES
├── includes // FOLDER CONTAINING THE PHP CODE TO SHOW SURVEY CARDS IN THE Questionnaire PAGE AND MAKE REST-API CALLS
│   ├── instruments.php //Questionnaire page
│   ├── redcap_api.php //REST-API
│   └── update_delete_user.php // UPDATE-DELETE USER INFO
├── redcap-wordpress.php // MAIN CODE WHICH IMPORT ALL includes/file.php
└── uninstall.php //FILE WHICH ALLOWS TO UNINSTALL THE PLUGIN FROM THE WORDPRESS PLATFORM
``` 

## Wordpress Plugins

### Installed Wordpress plugins

redcap-wordpress-plugin aside, other Wordpress plugins are installed : 

* **Ultimate member** : user management plugin, subscription and connection forms
* **All In One WP security** : security plugin which allows to filter ip-addresses and prevents from hacker attacks
* **Autoptimize** :  optimize mages for faster rendering
* **Cool timeline** : Timelines in media page
* **WP mail SMTP** : allows to send e-mails from Infomaniak server

#### Upgrade Wordpress and plugins

For security reasons and compatibility, you will need to update WordPress and all plugins regularly. Métasanté WordPress infrastructure is based on [Bedrock](https://roots.io/bedrock/), a WordPress boilerplate with modern development tools, easier configuration, and an improved folder structure. To manage your WordPress install and plugins, Bedrock uses Composer, a PHP dependency manager which makes development more reliable and helps maintain a better Git repository. To upgrade, downgrade and install new plugins or Wordpress you will have to use *composer*. The composer.json file describes the dependencies of your project. Most of upgrade and downgrade commands depend on this file. 


* Go into **develop** branch `git checkout develop`
* Run this command `composer update` . This last command upgrades all installed plugins to their last available version.  
* Test locally and if you're happy with your upgrades, it's time to push the new version to production. 
* [Deploy your changes!](#deploy-your-changes)


#### Install plugin
* Go into **develop** branch `git checkout develop`
* Find your plugin in the official [PHP package repository](https://packagist.org/) or the specific [Wordpress repository](https://wpackagist.org/) which contains all themes and plugins hosted on the WordPress plugin and theme directories. 
* Run this command with the right plugin name `composer require plugin/name`<sup>*</sup>
* The plugin is now ready to be installed in the [Wordpress plugins panel](https://metasante.ch/wp/wp-admin/plugins.php). Activate it
* Test locally and if you're happy with it, it's time to push your new plugin to production. 
* [Deploy your changes!](#deploy-your-changes)

> <sup>*</sup> For example for the Polylang plugin run: `composer require wpackagist-plugin/polylang` and good luck :four_leaf_clover: 

#### Uninstall plugin
* Go into **develop** branch `git checkout develop`
* Run this command with the right plugin name `composer remove plugin/name`
* Test locally and if you're happy with it, it's time to push your changes. 
* [Deploy your changes!](#deploy-your-changes)



## External modules
You can also develop or install custom modules for the REDCap project. REDCap provides many official custom plugins that extend REDCap default functionalities. You can find all official modules at this [link](https://redcap.vanderbilt.edu/consortium/modules/index.php).  

### redcap-geocoding
The redcap-geocoding module has been developed for the Métasanté project with the aim of geocoding users' addresses on the fly. The source code can be found at this [link](https://github.com/Metasante/redcap_geocoding_v1.0.0). 

### save-and-return-later-without-return-code
The save-and-return-later-without-return-code module has been developed with the aim of allowing the user to save and return later during the survey without return code. The source code can be found at this [link](https://github.com/Metasante/save_and_return_later_v1.0.0). 

## Unlock IP address
If a user forgets three times his/her password, Métasanté locks automatically his/her IP address. To unlock the ip address, [connect to the mysql database](#access-wordpress-database) and delete the ip address from the *vhsmx_aiowps_login_lockdown* table as follow : 

```sql
## Query the vhsmx_aiowps_login_lockdown table and write down the id you want to unlock
select * from vhsmx_aiowps_login_lockdown; 

## Delete the line where id = #id_you_want_to_unlock
delete from vhsmx_aiowps_login_lockdown where id = #id_you_want_to_unlock;
```

## Unlock insufficient/denied permission
When staging the changes with `git add .`, in case the following error messages appear:
```
## error: insufficient permission for adding and object to repository database .git/objects
## error: web/app/plugins/redcap-wordpress/includes/your_code.php: failed to insert into database
## error: unable to index file 'web/app/plugins/redcap-wordpress/includes/your_code.php'
## fatal: updating files failed
```
Use the command:
* `sudo chmod -R 777 /var/www/metasante.local`

When pushing the changes to the git repository with `git push origin develop`, the connection to the remote repository might be rejected by the server:
``` 
## git@github.com: Permission denied (publickey).
## fatal: Could not read from remote repository
``` 
Change the remote repository's URL:
* `git remote set-url origin https://github.com/Metasante/metasante.local.git`
