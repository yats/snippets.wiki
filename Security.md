# XEE (XML External Entity)

## Some important notions about XML

### XML Structure and main rules

* The first line of an XML specify the metadata. 
* Person is the root element, every xml should have one root element
* Tag names are case sensitive. 
* Certain characters in xml are not allowed (such as <>"') because the parse whould have a hard time finding the opening and the closing elements of a tag.

<img src="https://user-images.githubusercontent.com/1739845/120118002-22e3ce80-c188-11eb-9288-d30441d477df.png" alt="xml" width="250"/>

* The workaround for this something called Entities

<img src="https://user-images.githubusercontent.com/1739845/120123045-9dbae280-c1a4-11eb-98fd-c0ef7bc9c0cf.png" alt="xml" width="250"/>

### Entities

Entities are like variables that can be defined in a DTD (Document type definition) and reused in many places inside the document

<img src="https://user-images.githubusercontent.com/1739845/120123132-03a76a00-c1a5-11eb-8652-754b01786302.png" alt="xml" width="250"/>

There are 3 types of entities : 
* Global entity (The one that we just saw)
* General entity
* Parameter


_**General entity**_

Are sets of predefined variables used to allow writing of unauthorized characters by using their hexadecimal values 

<img src="https://user-images.githubusercontent.com/1739845/120123258-b7a8f500-c1a5-11eb-9962-097ea066803b.png" alt="xml" width="250"/>   

_**Parameter entity**_

Parameter entity are only allowed inside a DTD 

## How to exploit XML vulnerability 

There are three types of XEE, mainly InBand, Error and OOB 

### 1. Reading sensitive local files 

<img src="https://user-images.githubusercontent.com/1739845/120175130-c58a6480-c1fd-11eb-95e9-f842497c571b.png" alt="xml" width="250"/> 

The value of an entity can be fetch from external sources like a file, url or any uri by using the keyword `SYSTEM`

<img src="https://user-images.githubusercontent.com/1739845/120168934-56117680-c1f7-11eb-8814-35790ac990df.png" alt="xml" width="250"/> 

This way, you can read the content of a sensitive file like /etc/passwd.  

> ⚠️ Warning : If the content of the external source is similar to an XML syntax, the parse will throw an error

### 2. Server side request forgery 

Basically, it means that we can send request as a server by putting an url as the remote source 

<img src="https://user-images.githubusercontent.com/1739845/120176373-19e21400-c1ff-11eb-981c-5dbfafe35153.png" alt="xml" width="250"/> 





