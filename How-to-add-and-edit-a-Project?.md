# Add a project

To add a project:

1. Click on **'Add a Project'** in the top right of your screen.
2. If you haven't added any projects yet, you will also find a blue **'Add a Project'** button on the **Projects** page.

![add-project](https://cloud.githubusercontent.com/assets/8123056/15800204/a2f9e326-2a92-11e6-9424-df4415b76653.png)

This will open up a form for you to add **general information** about the project. The **general information** section of a project's information includes:

### 1. Project Identifier*

   The _Project Identifier_ is the reference number that is assigned to the project by the organisation. This identifier is concatenated with _organisation-identifier_ to generate a unique IATI Identifier for the project which will ensure that each new project is unique among all the projects (IATI activities) published to IATI's registry.

   This field is required information.

### 2. Project Title*

   This is the title of the project which the CSO has implemented or is implementing. This will be mapped with the Title element of the standard.

This field is required information.

### 3. General Description*

   This is the general overview of the project. This will be mapped to the description of the IATI standard with the description type “General” (code=1).

This field is required information.

### 4. Objectives

   This is the specific objectives of the project. This will be mapped to the description of the IATI standard with the description type “Objectives” (code=2).

### 5. Target Groups

   This is the details of groups that are intended to benefit from the project. This will be mapped to the description of the IATI standard with the description type “Target Groups” (code=3).

### 6. Project Status*

   This is the current status of the project being entered. This will list 6 options as defined in the [ActivityStatus codelist](http://iatistandard.org/202/codelists/ActivityStatus/).

This field is required information.

### 7. Sector*

   These are the thematic categories where the project is operating. _AidStream Tanzania_ will use only the [DAC 3 Digit Sector codelist](http://iatistandard.org/202/codelists/SectorCategory/).

This field is required information.

### 8. Start Date*

   This is the start date of the project and will be mapped to the activity-date of the standard with the type “Actual Start” (code=2).

This field is required information.

### 9. End Date

   This is the end date of the project and will be mapped to the activity-date of the standard with the type “Actual End” (code=4).

### 10. Project Country*

   These are the countries where the project is being implemented. Tanzania will be the selected by default. There are Tanzania CSOs who are operating in neighbouring countries as well. They will be able to select the country of their working here.

This field is required information.

### 11. Location

   The project location will the regions and districts for Tanzania only. If the organisation select different countries than Tanzania, the user will be able to add free text for region and district.

  **1. Region**

   These are the list of Tanzania regions from which the users will select the region where the project is operating. 

  **2. District**

   Once the region is selected, the list of districts from that region will be listed. The organisation may select any number of districts from the list if the project is operating in those particular districts.

### 12. Funding Organisation

   This is the organisation which provides funds to the project. There can be multiple funding organisations for a given project.

  **1. Organisation Name**

   This is the name of the organisation who funded the project. 

  **2. Organisation Type**

   This is the type of the organisation. The [OrganisationType codelist](http://iatistandard.org/202/codelists/OrganisationType/) as defined by standard contains 10 types, for e.g. government, international NGO, private sector and so on.

### 13. Implementing Organisation*

   This is the organisation that physically carries out the project. There can be multiple funding organisations for a given project.

  **1. Organisation Name**

   This is the name of the organisation who implemented the project. This should include the organisation who is reporting this project, in many cases unless the organisation is reporting the project on behalf of their partner organisations.

  **2. Organisation Type**

   This is the type of the organisation. The [OrganisationType codelist](http://iatistandard.org/202/codelists/OrganisationType/) as defined by standard contains 10 types, for e.g. government, international NGO, private sector and so on.

At-least one Implementing organisation must be entered.

### 14. Results/Outcomes Documents

   This is the document related to results/outcomes/outputs/impacts of the project. This will be mapped to the document-link of the IATI standard with the document type “Results, outcomes and outputs” (code=A08). 

  **1. Title**

   This is the short title that describes the document.

  **2. Document Url**

   This is the link of the document that highlights the results/outcomes of the document. The system allows the organisations to upload the document, get the link and put it in the system. The organisations may also upload the document in their website, dropbox or other online services and put that link in this field.

### 15. Annual Reports

This is annual reports of the project. This will be mapped to the document-link of the IATI standard with the document type “Annual report” (code=B01). 

  **1. Title**

   This is the short title of the annual report.

  **2. Document Url**

   This is the link of the annual report. The system allows the organisations to upload the document, get the link and put it in the system. The organisations may also upload the document in their website, dropbox or other online services and put that link in this field.

> **Note:** Please keep in mind, the information marked with red asterisk "*" has to be filled out.

![create activity](https://cloud.githubusercontent.com/assets/8123056/15800307/18577514-2a95-11e6-8127-47fc15094c59.png)

After you have added these information, please click on the blue button that says, "**Create Project**" and then you will be redirected to the **project's overview page**.

# Duplicate a project

You can also create a duplicate of an existing project. To duplicate a project,

1. Select **"Projects"** from the sidebar menu on the left of your screen. This will open a page with all of your projects listed.
2. On the **Actions** column, click on the paper icon.

![duplicate](https://cloud.githubusercontent.com/assets/8123056/15800344/2c732fec-2a96-11e6-94e4-a37191f172d8.png)

After the duplicate project is created, you will be greeted with a **success message**.

The duplicated project contains all the information except:

- Results/Outcomes Documents
- Annual Reports
- Transactions
  + Disbursement
  + Expenditure
  + Incoming Funds

> **Note:** Please bear in mind that the projects must have unique **Project Identifier**.

# Edit a project

There are two ways to edit a project.

1. Click on **Project** from the left menu. This will take you to the list of projects. Under the Actions column, you will find a pen icon. Please click on this icon and this will take you to the form where you can edit your project's general information.

![edit1](https://cloud.githubusercontent.com/assets/8123056/15800364/91586512-2a96-11e6-9b5e-331a4829a7e2.png)

2. In the **project overview** page, you can find a edit button on right of the project title. Please click on this to get to the form where you can edit your project's general information.

![edit2](https://cloud.githubusercontent.com/assets/8123056/15800374/d638c352-2a96-11e6-9202-d6db8c286124.png)

# Delete a project

To delete a project,

1. Select **"Projects"** from the sidebar menu on the left of your screen. This will open a page with all of your projects listed.
2. On the **Actions** column, click on the bin icon.

![deleteproject](https://cloud.githubusercontent.com/assets/8123056/15800700/258eec8e-2aa0-11e6-9ef8-c6d34935a6e4.png)

# Override Project default values

This is an option for you to override the default values for the project you are on. To do this,

1. Click on "**Override Project Default values**" which you will find on the project overview page to the top right.

   ![override default](https://cloud.githubusercontent.com/assets/8123056/15804456/7c1bb752-2b28-11e6-9278-645f1edb832e.png)

2. It will take you to a form with **Default currency** and **Default language**, you can make changes here.
3. Then click on the blue button that says, "**Override**".

![project defaults form](https://cloud.githubusercontent.com/assets/8123056/15804457/7e54789c-2b28-11e6-9f50-03862a50dcac.png)


After you have done this, the default values for this project will be overridden from what you have set the values on the settings page.

> Great! now you know how to add, duplicate, edit and delete a project. Next [learn how to add Budgets and Transactions](https://github.com/younginnovations/aidstream-tz/wiki/How-to-manage-Budgets-and-Transactions%3F)