## Overview

[Azure Web App for Containers](https://azure.microsoft.com/en-us/services/app-service/containers/) provides a very simple way to deploy containerized applications on Windows (or Linux). This fully-managed platform eases infrastructure maintenance and supports built-in auto scaling and load balancing.

## Goals for this walkthrough

This walkthrough shows you how to create a new Azure Web App for Containers and how to deploy eShopModernizing apps into this new app service.

## Instructions

First, you'll need an Azure account. [Create a free account now](https://azure.microsoft.com/en-us/free/) if necessary. Next, create an Azure App Services Web App. In the Azure Portal, add a new "App Services" resource (you can search for this term in the add dialog). Fill out the form as shown here:

![image](https://user-images.githubusercontent.com/1899987/57740820-aefd2900-7687-11e9-927d-9893d4745755.png)

- Choose your subscription and a resource group (create a new one if desired)
- Give the app a unique name (with an available URL)
- Choose 'Docker Image' for the Publish option
- Make sure to choose Windows for the Operating System
- Choose an App Service Plan that will accommodate your app (it should be at least the PC3 size)

**Note:** In order to use a Windows Container for an eShopModernizing app you'll need to select at least a PC3 option. This app includes the SQL Server container image, which alone is about 15 GB, and also includes the ASP.NET container image, which is about 14 GB. The PC2 option has a maximum total size of 19 GB, and will result in an error if it is used.

Click 'Next: Docker >`.

![image](https://user-images.githubusercontent.com/1899987/57740862-e370e500-7687-11e9-875d-c575603d2072.png)

Configure Docker as follows:

- Image Source: Docker Hub
- Access Type: Public
- Image and tag: eshop/modernizedmvc:master

Click 'Review and Create'.

![image](https://user-images.githubusercontent.com/1899987/57740873-f84d7880-7687-11e9-853e-ddc92feca752.png)

Review the options, which should be similar to those shown in the image above.

Click 'Create'. The deployment will commence, and in a few moments you should see a confirmation that the container is deployed and starting up.

![image](https://user-images.githubusercontent.com/1899987/57740909-1c10be80-7688-11e9-9bbf-9588662ceeac.png)

Click 'Go to resource' and you'll be taken to the resource's overview in the Azure Portal.

![image](https://user-images.githubusercontent.com/1899987/57741254-02707680-768a-11e9-9ebd-7cca36472226.png)

Click 'Browse' to navigate to the site. It may still be starting, in which case you'll see a screen like this one:

![image](https://user-images.githubusercontent.com/1899987/57741218-c1786200-7689-11e9-82e2-9619578d047f.png)

To review the app's configuration and its current status, click on `Container settings` in the Azure Portal for the app service:

[![image](https://user-images.githubusercontent.com/1899987/57741312-49f70280-768a-11e9-9091-aaf9064b09cc.png)](https://user-images.githubusercontent.com/1899987/57741312-49f70280-768a-11e9-9091-aaf9064b09cc.png)

Refresh and scroll down through the logs to see the progress as the container is downloaded and configured. Also, turn on Continuous Deployment if you'd like to have the container automatically updated any time a new version is published to the registry. Here you can see CD is enabled, and Azure is successfully swapping the new container with the old one, as noted in the logs:

[![image](https://user-images.githubusercontent.com/782127/58737392-563fc700-83cf-11e9-85dc-0c9af3fd7a59.png)](https://user-images.githubusercontent.com/782127/58737392-563fc700-83cf-11e9-85dc-0c9af3fd7a59.png)

Once the app is up and running, you should see something like this:

![image](https://user-images.githubusercontent.com/782127/58737306-052fd300-83cf-11e9-8581-24ce6829a65c.png)

## WebForms and WCF App Instructions

The instructions for publishing the modernized Web Forms and WCF applications are similar to those shown above for the ModernizedMVC app. The most important difference is obviously the name of the image to use. When you configure Docker's *Image and tag* setting, use `eshop/modernizedwebforms:master` for Web Forms and `eshop/wcfservice:master` for the WCF service (that the Windows Forms application communicates with over HTTP).

Once deployed, the modernized Web Forms app should look like this:

![image](https://user-images.githubusercontent.com/782127/58737894-5a6ce400-83d1-11e9-992d-2cbcea6192f5.png)

and the WCF Service should look like this (navigate to `/CatalogService.svc`):

![image](https://user-images.githubusercontent.com/782127/58737945-94d68100-83d1-11e9-8300-a5223ce03ea8.png)


