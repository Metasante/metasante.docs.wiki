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

3. [New study group](#new-study-group)

4. [REDCap API](#redcap-api)

   4.1 [API token](#api-token)

   4.2 [API playground](#api-playground)
 
5. [redcap-wordpress plugin](#redcap-wordpress-plugin)

6. [Shazam](#shazam)

7. [External modules](#external-modules)
   
   7.1 [redcap-geocoding](#redcap-geocoding)
 
   7.2 [save-and-return-later-without-return-code](#save-and-return-later-without-return-code)

## Development environment
 
As shown in the [_Architecture_](https://github.com/romanoe/metasante.docs/wiki#architecture) paragraph, Métasanté platform is composed by 

* WordPress in the frontend<sup>1</sup> (PHP) 
* REDCap in the backend<sup>1</sup> (PHP)

Most of the frontend can be modified via the WordPress platform. However, **redcap-wordpress** plugin or other REDCap plugins need some local development. 

> <sup>1</sup>_Abuse of language. These two technologies can't be defined as _frontend_ and _backend_ since both technologies have their own frontend and backend. For the sake of simplicity, I will call them in this way because the Métasanté platform is where users answer the questions, and the REDcap platform is where the data is stored_

### Git reminders 
All changes need to be versioned and git should do the job but... you need to know git to make it work! 
Most of the time, the following commands will work<sup>2</sup> :
 
* `git add .`
* `git commit -m 'message'`
* `git push origin master` 

> <sup>2</sup> _If you have only a branch master and you love living on the line_ :skull: 

However, Métasanté has two main branches: 

* **develop** : the development environment 
* **master** : the production environment 

Before deploying to production, you should always test your changes on the **develop** branch and then push them to the **master** branch. But how to do that? 

* Go to **develop** branch `git checkout develop`
* Do your changes`git commit -m 'message'`
* Stage and commit your changes

     1. Stage the file you changed:  `git add path/to/file/changed` <sup>3</sup>
 
     2. Commit your changes `git commit -m 'message'`

     3. Push your changes on branch **develop**: `git push origin develop`

* Go to **master** branch `git checkout master`

* Pull **develop** changes `git pull origin develop`

Now your local branch **master** is up to date and it's time to push in production. To do so: 

* `git add .`
* `git commit -m 'message'`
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

## New study group
As shown in [Reseacher documentation](https://github.com/romanoe/metasante.docs/wiki/Researcher-documentation#study-group), you may want to add new study groups (called Arms in REDcap) to the Métasanté project. By far, four study groups exist:

* Tests Métasanté
* Plaines-de-Loups
* Yverdon-les-Bains
* Effets du bruit

Each group has its own surveys, and you can enable any survey to any study group you want. For further information about the creation of new study group in REDCap, please refer to the [Study group](https://github.com/romanoe/metasante.docs/wiki/Researcher-documentation#study-group) chapter in the Researcher documentation. 

In order to allow users to choose the study 

 

## REDCap API
### API token
### API playground

## Redcap-wordpress plugin
A PHP plugin to interface between REDCap (redcap.unisante.ch) and Métasanté (metasante.ch).  

## Shazam

## External modules
 
### redcap-geocoding

### save-and-return-later-without-return-code
