#Erviz

### Introduction

Erviz helps you create relational database schema very easily just by writing a text file in predefined format and it will generate a png as a end result for your database.

### Features

* Create relational Database Schema
* Define Relations

### Installation

* Install java
* Install graphviz
* Download and extract erviz
* Give permission to setup.sh file
* Run setup.sh 

### How to use

* Write the relations in predefined Format.
* Run by using  

    ``./erviz.sh -i your_model.txt -o graph.dot``

* Then run this to get png image

    ``./convert-files.sh graph.dot``
