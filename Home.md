# Cytoscape Cyberinfrastructure Wiki

![](http://cl.ly/Xkwf/cytoscape-flat-logo-orange.png)

This wiki is a _cookbook_ for creating easy-to-deploy Cytoscape CI microservices.  For now, sample code is written in Python, but __this does not mean CI services should be implemented in Python__.  In future, examples in other languages will be available. 

## Target Audience
This tutorial is designed for:

* Scientists
    * With some programming experience
    * Have small scripts or applications, but not published as services
* Programmers
    * Looking for simple way to deploy your application as a RESTful API

## Getting Started
By following this document, you can deploy your own (micro) services using modern tools including Docker and Flask.

### Requirements
To implement Cytoscape CI services with this template, you need to learn some modern technologies:

1. [Git](http://git-scm.com/) and GitHub
1. [Docker](https://www.docker.com/)
1. [Python](https://www.python.org/)
1. [Flask](http://flask.pocoo.org/)
1. [Flask-RESTful](https://flask-restful.readthedocs.org/)

----

## Building Development Environment 
* [Installing Docker](How-to-Install-Docker)
* [Running template service on Docker](Run-Sample-Service)

## Developing Your Own Services
* [Create your own service](Create-New-Service)

## Deployment
* [Deploy your service to production environment](Deploy-Services)

## Using Docker Machine
* [Using Docker Machine as your host machine manager](Docker-Machine)

----

## Note
This project is still pre-alpha and experimental.  If you find any problems, please let me know (kono ucsd edu).