To start publishing your project data to the IATI registry, you need to add details to your new AidStream account. To do so, open the **Settings** page; you can access this page by clicking on **Settings** in the sidebar menu located along the left hand side of the screen.

> **Please note:** You will _**not**_ be able to start publishing your projects through AidStream until you enter all of the required information.

You will need to establish your organisation's settings for the following categories of information: 

* Reporting Organisation Information
* IATI Registry Information
* Automatically Update option
* Default Values

### Reporting Organisation Information

This is information about your organisation, which will be common to all your projects. You will only need to enter this information once, and all your projects will use this same organisational information when you generate IATI-compliant project XML files.

1. **Organisation Name**

   This is the name of the organisation whose projects will be added to AidStream via this account.

2. **Organisation Identifier**

   This is the unique identifier of the organisation, which should be generated as per the standard.

3. **Organisation Type**

   This is the type of organisation, as defined by the [OrganisationType codelist](http://iatistandard.org/202/codelists/OrganisationType/).


### IATI Registry Information

AidStream requires **Publisher ID** and **API Key** to be able to automatically add and update your files to the [IATI Registry](http://iatiregistry.org/). To enable this to happen you need to firstly register as a user with the IATI Registry and then enter your IATI Registry details into AidStream’s **IATI Registry Information** setting page.

#### 1. Registering as a user with the [IATI Registry](iatiregistry.org)

You will need to set up a user account and create a publisher account on [IATI Publisher Registry](http://www.iatiregistry.org/publisher) before you can configure your organisation's settings. Instructions on how to do this are on the [Registry website](http://www.iatiregistry.org/help).

**Publisher ID **

When creating an account on the IATI Registry, you will be asked to choose a Publishing ID. We recommend that you use the same identifier as you have specified on your AidStream account, as explained on the [Registering an organization userguide page here](https://github.com/younginnovations/aidstream-new/wiki). 

#### 2. Enter your IATI Registry information into AidStream

Once you have created an account in the IATI Registry you will need to enter your Publisher ID and API Key into the AidStream setting page (see below).  

**API Key**

You can find your API Key by logging onto the IATI Registry, clicking the 'My account' tab from the user account dashboard, and scrolling down.
The API key is clearly marked and looks like a series of numbers and letters, coloured red (see below). 

![iati_registry_api_key](https://cloud.githubusercontent.com/assets/8382151/13875041/9c5ff44e-ed23-11e5-8e22-1ad67808718d.png)

You will need to copy your API Key and paste it into the correct field in AidStream’s  **IATI Registry Information** setting page below:

<Settings page image here>

### Automatically update option

You will be asked if you want AidStream to automatically update the IATI Registry with the changes you make to any of your projects in AidStream.

To enable automatic updates, select the ‘**Yes**’ option in the AidStream settings page (see above). 

If you choose to leave this option as ‘**No**’, you will have to manually publish files from AidStream to the IATI Registry. The IATI XML files will be created for you, but you will have to manually publish this file to the IATI Registry. The process to do so is discussed on page, "[[How to publish project?]]".


### Default Values

There are two fields of information which you can set the same for all of your projects. By setting these fields to default values under the **Default Values** section, you will not have to re-enter them each time you add a new project.

The two fields are,

1. **Default currency**
2. **Default language**

You can always override these information for a project by using the **Override Activity Default** option which you will find on the project overview page on the top right of the page.

> Now that you have set up your account and all ready to publish your project data to the IATI Registry, learn [[How to add and edit a Project?]]