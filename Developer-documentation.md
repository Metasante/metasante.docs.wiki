Welcome to the Métasanté wiki!

# Table of Contents
1. [Development environment](#development-environment)

1. [Server](#server)

   1.1 [Infomaniak](#infomaniak)
  
   1.2 [SSH connection](#ssh-connection)

   1.3 [Access Wordpress database](#access-wordpress-database)


2. [Survey deployment](#survey-deployment)

   2.1 [Enable survey](#enable-survey)

   2.2 [Upload survey picture](#upload-survey-picture)

3. [REDCap API](#redcap-api)

   3.1 [API token](#api-token)

   3.2 [API playground](#api-playground)
 
4. [redcap-wordpress plugin](#redcap-wordpress-plugin)

5. [Shazam](#shazam)

6. [External modules](#external-modules)
   
   6.1 [redcap-geocoding](#redcap-geocoding)
 
   6.2 [save-and-return-later-without-return-code](#save-and-return-later-without-return-code)

## Development environment
 
As shown in the [_Architecture_](https://github.com/romanoe/metasante.docs/wiki#architecture) paragraph, Métasanté platform is composed by 

* WordPress in the frontend<sup>1</sup> (PHP) 
* REDCap in the backend<sup>1</sup> (PHP)

Most of the frontend can be modified via the WordPress platform. However, **redcap-wordpress** plugin, a custom plugin designed to interface between metasante.ch et redcap.unisante.ch, needs some local development. 

> <sup>1</sup>_Abuse of language. We cannot really define these two technologies as _frontend_ and _backend_ since both technologies have their own frontend and backend. For the sake of simplicity, I will call them in this way because the Métasanté platform is where users answer the questions, and the REDcap platform is where the data is stored_

## Server
#### Infomaniak

Métasanté platform is hosted in a managed Infomaniak server where you can manage the domain name (metasante.ch), the email (stephane.joost@metasante.ch) and the hosting server. 

* Link: [manager.infomaniak.com](https://manager.infomaniak.com)

#### SSH connection
You will need to access the server in order to be able to commit changes to the redcap-WordPress plugin and other custom PHP changes. In order to connect to the server, do the following: 

#### Access WordPress database
WordPress has its own database and can be accessed as follow: 

## Survey deployment
A researcher should have contacted you for deploying a new survey. 
### Enable survey

First of all, enable the new survey and change the following instrument properties: 


### Upload survey picture
Choose the survey picture and name it as the survey name. For example:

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

The new survey with the new image should now appear !

## REDCap API
### API token

### API playground

## Redcap-wordpress plugin

## Shazam

## External modules
 
### redcap-geocoding
 
### save-and-return-later-without-return-code
