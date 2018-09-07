# Content 
1. [Definition](#definition)
2. [Request](#request)
3. [HTTP Methods](#http-methods)
4. [Endpoint](#endpoint)
5. [Domain Class](#domain-class)
6. [Repository](#repository)
7. [Controller](#controller)
8. [Annotations](#annotations)
8.1 [Repository](#1-repository)
8.3 [Entity](#2-entity)
8.3 [RestController](#3-restcontroller)


# Definition
Representational State Transfer is a architectural style to develop web services.
# Request
Request will make through an URL
# Returning Format
* HTML
* JSON
* XML
# HTTP Methods
* Get: get information from the Data Store
* Put: replace/update information from the data store
* Post: create and store new information
* Delete: remove information fron de data store
# Endpoint
Endpoint is a representation of an HTTP method through a path. it is used to perform an action. It is consumed into a view or application.
# Domain class
A Domain class is a representation of an object or entity in database or concept
# Repository
A repository is an interface which takes a domain class to manage information 
# Controller
A controller is a class which contains methods identified by a path(endpoint) to perform operations.
# Annotations
Here are some of the most common annotations used to build a basic Rest app
## 1. @Repository 
 Create a repository interface. In this one we define operations to the data base. There are some methods already defined like
* findById(): Find a row in database based on an ID
* findAll(): read all rows in database 
* save() : update and create 
## 2. @Entity 
It is used to map tables from the database. Some of the related annotations are
* @Table: it contains informations related to a table in database
* @Id: it indicates the promary key or id of a table
* @Column: it contains informations about a column in data base
* @JoinColumn: it indicates the columns which contains the foreign key or the joining column
## 3. @RestController 
It indicates that a class will be a controller that receives and produces JSON content. Some of the related annotations are 
* @Autowired 
It is used to inject a dependency. Exmample: It is used to inject the repository into the controller class 
* @GetMapping: it is used to map a get request. It indicates that a method will be a get request  
* @PostMapping: it is used to map a post request. it indicates that a method will be a post request
* @PutMapping: it is used to map a put request. it indicates that a method will be a put request
* @DeleteMapping: it is used to map a delete request. it indicates that a method will be a delete request
* @RequestBody: the method will receive an object as a parameter 
* @PathVariable: the method will receive a simple parameter in the form: /request/form/{var}. Example: /getEmployee/1
* @RequestParam: the method will receive a simple parameter in the form: /request/form?id=1. Example: /getEmployee?id=1