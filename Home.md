Capi5k is an attempt for making the deployments on Grid'5000 (and beyond) easier, reusable and shareable. It is based on the use of modules, each module will install and configure something on nodes. You can write your own modules and publish them so that everyone can reuse them.

A Capi5k project can be seen as a mixin of Capistrano tasks. 

Capi5k consists in a set of convention over Capistrano, and npm. It also makes use of xp5k for job submission and deployment on Grid'5000. 

Don't forget that it is very very experimental !

## Users and developpers

* See the prerequisites : 

[Prerequisites](Prerequisites)

## Users 

[Getting started](Getting-started)

* Install your first module, and deploy it.

[Use a project](Use-a-project)

* Customize your deployment. 

[Customizations](Customizations)

## Developpers

* The first step to learn capi5k is to try to build a new project, you can follow the tutorial :

[Create a project](Create-a-new-project)

* For those who want to create a new capi5k module, have a look to :

[Create a module](Create-a-new-module)

## Restrictions

* Modules cannot be nested : that's because npm management system doesn't fit into the way we load the recipes. 