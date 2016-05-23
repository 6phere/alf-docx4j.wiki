# Alfresco-Docx4j metadata exporter Wiki
Alfresco-Docx4j metadata exporter is an Alfresco module that allows us to export metadata of a node into a docx or xlsx document, using a template.  
This module is composed by two different amp packages:  
* **alf-docx4j-repo-amp**. Contains an action and a webscript endpoint to expose the core logic. Repo module can be deployed alone, it's not needed deploy share module.
* **alf-docx4j-share-amp**. Contains an action link for documents in Share.

## Getting started
### Run the system
The project has been built using [Alfresco SDK 2.2.0](http://docs.alfresco.com/5.1/concepts/alfresco-sdk-intro.html) maven archetype.  
To run the system, clone the repository and run this command locally  
>     ./run.sh  

Once the system is loaded, you can access to Alfresco Repo using this url:
> <http://localhost:8080/alfresco>  

You can use this one to access to Share:
> <http://localhost:8080/share>  

Use **admin/admin** as username and password.  
### Export metadata using repo webscript
To run metadata exporter using Alfresco repo webscript, conduct these steps:  

(1) Access to **Sixphere Services** webscript section, using this url:  

> <http://localhost:8080/alfresco/s/index/family/Sixphere%20Services>  

where you can read Alfresco docx4j integrator GET descriptor. Below parameters can be used:
* **nodeRef**. It's the Alfresco nodeRef of the node we want to extract its metadata.
* **templateRef**. It's the Alfresco nodeRef of the template (docx or xlsx) document to print the metadata.
* **name**. It's the name we want for document where metadata will be exported.

(2) Using your browser, or another http client, run the GET call to that endpoint, providing the correct parameter values.  

Into Resources folder of this repository you can find some template examples:
* **[Template.xlsx](https://github.com/6phere/alf-docx4j/raw/master/resources/examples/Template.xlsx)**.
* **[Template.docx](https://github.com/6phere/alf-docx4j/raw/master/resources/examples/Template.docx)**.

In both of them you can see codes like this:

>    ${name}  
>    ${title}  
>    ...  

This is the way you can create whatever template you need, you only need to add the name of the metadata you want to print, using that sintax **${name_of_the_metadata}**  

### Export metadata in Share
To use this module in Share you can run the action Export Metadata, available in the set of actions for a document.

![action](https://raw.githubusercontent.com/6phere/alf-docx4j/master/resources/images/action.png)

This action will run the metadata exporter using as template which one named like **content_type-template.xxxx** where content_type is the content type of the node you want to extract and print its metadata, and xxx is docx or xlsx. So you can see in the previous image a template named content-template.docx, then this template will be used to export the metadata of any document of type cm:content.