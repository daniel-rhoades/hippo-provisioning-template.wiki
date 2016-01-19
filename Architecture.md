# Architecture

This section outlines the architecture used for this project to establish a [Content Management System or "CMS"](https://en.wikipedia.org/wiki/Content_management_system) for a website.

## Conceptual Architecture

These are the following concepts that will be need to realised in this architecture:

* Content Authoring (or Management) - Administrative component which supports the editing of content;
* Content Delivery - Public facing component which is in practice the actual website;
* Content Repository - Storage of all the authored content, both the Content Authoring and Content Delivery components link to a common Content Repository

## Logical Architecture

[Hippo CMS](http://www.onehippo.org) will be used to realise key conceptual components.  The information below is correct as of January 2016 using Hippo CMS 10.

By default, this architecture separates out the logical CMS and HST ("site") components as detailed in [Hippo System Architecture docs] (http://www.onehippo.org/library/deployment/system-architecture.html):

* Content Authoring - Hippo CMS component;
* Content Delivery - Hippo HST (a.k.a "site") component;
* Content Repository - Hippo Repository.

[TBC - insert diagram]

In addition, Hippo requires the following additional components:

* [Reverse Proxy](https://en.wikipedia.org/wiki/Reverse_proxy) - To modify HTTP request/responses to the Application Server hosting the Hippo components;
* [Application Server](https://en.wikipedia.org/wiki/Application_server) - Running the Hippo CMS and HST components;
* [Database Server](https://en.wikipedia.org/wiki/Database_server) - To back the Hippo Content Repository.

[TBC - insert diagram]

The following components have been chosen to realise those additions:

* [Nginx](https://www.nginx.com) as the Reverse Proxy, Nginx is a very fast web server with a low footprint, it is open source with commercial support available;
* [Apache Tomcat](http://tomcat.apache.org) as the recommended Java Application Server (or rather Container);
* [MySQL](http://www.mysql.com) as the recommended RDBMS (Database Server).

[TBC - insert diagram]

The recommended OS platform for the above is Linux, specifically Ubuntu 14.04.

If you are running the Hippo Enterprise stack, then more supported options are available.  For further environment specifics see Hippo's documentation on [System Requirements](http://www.onehippo.org/library/about/system-requirements.html).

## Deployment Architecture

The are a number of further components that will be required to support reliable web platform running Hippo.

Firstly, the Application Servers should run in a clustered configuration with automated failover.  Secondly, the Application servers should be provisioned in multiple availability zones (AZs) with your hosting provider to protect against single AZ failures.  This setup requires a Load Balancer to balance between nodes across availability zones.  The Load Balancer itself requires a redundant setup in case of primary failure.  An automated DNS failover policy should also be in place to direct traffic to a health Load Balancer.

Each web server instance will host the following components, depending on it's type:

* Content Authoring
  * Reverse Proxy (Nginx)
  * Application Server (Tomcat)
  * Content Authoring (Hippo CMS)
  * Content Delivery (Hippo HST) (this is required for previewing during Authoring)
  * Content Repository
* Content Delivery
  * Reverse Proxy (Nginx)
  * Application Server (Tomcat)
  * Hippo Content Delivery (Hippo HST)
  * Hippo Content Repository

The database server will host the Content Repository.  Like the Application Servers, it will also be clustered, available across AZs, with automated failover.

[TBC - insert diagram]