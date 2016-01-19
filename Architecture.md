# Architecture

This section outlines the recommended architecture for a Hippo production deployment as detailed in the Hippo documentation.

## Logical Architecture

By default, this deployment separates out the logical CMS and HST ("site") components as detailed in [Hippo System Architecture docs] (http://www.onehippo.org/library/deployment/system-architecture.html#Clustering):

* CMS or "Content Authoring" - Administrative component which supports the editing of content;
* HST (a.k.a "site") or "Content Delivery" - Public facing component which is practice the actual website;
* Content Repository - 