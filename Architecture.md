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

In addition, Hippo requires the following additional components:

* [Reverse Proxy](https://en.wikipedia.org/wiki/Reverse_proxy) - To modify HTTP request/responses to the Application Server hosting the Hippo components;
* [Application Server](https://en.wikipedia.org/wiki/Application_server) - Running the Hippo CMS and HST components;
* [Database Server](https://en.wikipedia.org/wiki/Database_server) - To back the Hippo Content Repository.

The following components have been chosen to realise those additions:

* [Nginx](https://www.nginx.com) as the Reverse Proxy, Nginx is a very fast web server with a low footprint, it is open source with commercial support available;
* [Apache Tomcat](http://tomcat.apache.org) as the recommended Java Application Server (or rather Container);
* [MySQL](http://www.mysql.com) as the recommended RDBMS (Database Server).

The recommended OS platform for the above is Linux, specifically Ubuntu 14.04.

If you are running the Hippo Enterprise stack, then more supported options are available.  For further environment specifics see Hippo's documentation on [System Requirements](http://www.onehippo.org/library/about/system-requirements.html).
