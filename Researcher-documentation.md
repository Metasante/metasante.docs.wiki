Welcome to the Métasanté wiki!

# Table of Contents
1. **[Login to REDCap](#login-to-redcap)**
2. **[Survey design](#survey-design)**

    2.1. [Create a new survey](#create-a-new-survey)

    2.2. [Add fields (questions)](#add-fields)

    2.3. [Enable survey](#enable-survey)

3. **[Study group](#new-survey-group)**

    3.1. [Create a new study group](#create-a-new-study-group)

    3.2. [Enable survey for a study group](#enable-survey-for-a-study-group)

4. **[Survey deployment](#survey-deployment)**
5. **[Export data](#export-data)**
6. **[Explore and export data codebook](#explore-and-export-data-codebook)**
7. **[REDCap resources](#redcap-resources)**

## Login to REDCap
Métasanté projects are hosted by Unisanté at this [link](https://redcap.unisante.ch/). Log in with your email and password that has been set for REDCap. If you don't have a username or password or have forgotten it, please contact the [Project manager](mailto:stephane.joost@metasante.ch). 

If you've been able to log in, you should have access to [Métasanté projects](https://redcap.unisante.ch/index.php?action=myprojects). Please click on **Métasanté 2** project and you can start designing your first survey!
 
## Survey design
This wiki does not intend to give a full documentation of REDCap but intends to give the workflow to follow for deploying a new survey on the [Métasanté platform](https://metasante.ch). The official REDCap documentation and resources can be found in the [REDCap resources](#redcap-resources) paragraph.  

#### Create a new survey
You are ready to create your first survey. Click on the Designer button (left side of the page, under **Project Home and Design** menu) and create a new survey as shown below: 
![Create instrument ](https://github.com/romanoe/metasante.docs/blob/master/gif/create_instrument.gif)


#### Add fields (questions)
Once you have created a new survey, you should add new fields (questions) to this survey. You can choose between 12 types of fields (checkboxes, descriptive texts, true/false, sliders etc.). 

![Add fields ](https://github.com/romanoe/metasante.docs/blob/master/gif/add_fields.gif)

To explore the REDCap field types please visit this [link](https://education.arcus.chop.edu/redcap-tips-field-types/). 

If you want fancy field types which are not provided by default, contact the Project manager (who's also the developer) who will develop a new custom field depending on your needs. 

## Study group
You may want to add new study group (called _Arm_ in REDcap) to the Métasanté project. By far, four study groups exist: 

1. Tests Métasanté
2. Plaines-de-Loups
3. Yverdon-les-Bains
4. Effets du bruit

Each group has its own surveys, and you can enable any survey to any study group you want. 

#### Create a new study group
To create a new study group, follow the following steps:  

***

> :exclamation: **Note: always name the first event as ``Event 1``, the second ``Event 2`` and so on.** :exclamation:


***

***

> :exclamation: **the ``Record id`` survey must be checked for ``Event 1``. ``Record id`` survey stores the unique identifier and is not visible in the Questionnaire page** :exclamation:


***
![Create study group ](https://github.com/romanoe/metasante.docs/blob/master/gif/create_study_group.gif)





#### Enable survey for a study group
Go to the project properties panel and enable the new survey to the study group you want as follow: 
![Enable survey for a study group](https://github.com/romanoe/metasante.docs/blob/master/gif/assign_instrument.gif)

## Survey deployment
You're mostly done with your first instrument. You should contact the Project Manager and let him-her know that you're ready to deploy a new survey. The Project manager will then enable your survey, choose an appropriate picture for your survey and finally deploy it to the Métasanté platform. 

## Export data
Go to _Rapports et exportations_ (left side of the page, under **Applications** menu). You will be redirected to the [data export page](https://redcap.unisante.ch/redcap_v10.3.3/DataExport/index.php?pid=142). You can both export the whole data or only a given survey/study group. 

![Export data ](https://github.com/romanoe/metasante.docs/blob/master/gif/export_data.gif)

 
## Explore and export data codebook 
![Data codebook ](https://github.com/romanoe/metasante.docs/blob/master/gif/data_codebook.gif)

## REDCap resources

* [Training videos](https://redcap.unisante.ch/index.php?action=training)
* [Help & FAQ](https://redcap.unisante.ch/index.php?action=help)





