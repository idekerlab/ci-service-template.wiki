# Cytoscape Cyberinfrastructure
### Cytoscape CI Service Developer Guide

![](http://cl.ly/Xkwf/cytoscape-flat-logo-orange.png)

## What's New
* __11/12/2015: New: [CI Service Developer Ladder](CI-Service-Developer-Ladder)__
* __10/27/2015: Wiki partially updated for new template.__
* __9/24/2015: This site is under major updates.  Please wait until I finish the updated instruction.__  


This wiki is a _cookbook_ for creating easy-to-deploy Cytoscape CI microservices.  For now, sample code is written in Python, but __this does not mean CI services should be implemented in Python__.  In future, examples in other languages will be available. 

## Target Audience
This tutorial is designed for:

* Scientists
    * With some programming experience
    * Have small scripts or applications, but not published as services
* Programmers
    * Looking for simple way to deploy their applications as RESTful API

## Requirements
To implement Cytoscape CI services with this template, you need to learn some modern technologies:

### Source Code Management
* [Git](http://git-scm.com/)

### Deployment
* [Docker](https://www.docker.com/)
    * [Installing Docker](How-to-Install-Docker)

## CI Developer Ladder
This document is designed to learn how to develop new RESTful services step-by-step.  Please read this Document first!

* [Cytoscape CI Developer Ladder](CI-Service-Developer-Ladder)

## Building Development Environment 
* [Running template service on Docker](Run-Sample-Service)

## Developing Your Own Services
* [Create your own service](Create-New-Service)
* [Testing and Debugging](Test-and-Debug-Services)

## Deployment
* [Deploy your service to production environment](Deploy-Services)

## Note
This project is still pre-alpha and experimental.  If you find any problems, please let me know (kono ucsd edu).