# XEE (XML External Entity)

## Useful resources 

https://mohemiv.com/all/exploiting-xxe-with-local-dtd-files/  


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

Data type definition can be stored in an external file (just like imports) 

<img src="https://user-images.githubusercontent.com/1739845/120176967-cae8ae80-c1ff-11eb-81fe-ea571eeb6af4.png" alt="xml" width="350"/> 

This is a useful feature as it allows to separate the data type definition from its structure. But It also a security breach. 
 In fact, inside a DTD, you can use parameter entity to define an entity inside another one

For example, the following code will be parsed 

![image](https://user-images.githubusercontent.com/1739845/120183259-62053480-c207-11eb-9d53-8a84d63c93f1.png)

And will turn to this once parsed : 

![image](https://user-images.githubusercontent.com/1739845/120183421-95e05a00-c207-11eb-8911-a3cb075e70da.png)

With parameter entities, you can fetch the content of a local file and use it to send data to an external URI just like the example below 

![image](https://user-images.githubusercontent.com/1739845/120185286-e789e400-c209-11eb-9d3b-f2949f6cadf4.png)

Which once parsed, will look like this 

![image](https://user-images.githubusercontent.com/1739845/120186117-fb821580-c20a-11eb-84c9-2230fb5934a0.png)

### CDATA 

CDATA stands for Character Data and it's a special syntax that helps you insert characters that will not be parsed by the xml parser 

<img src="https://user-images.githubusercontent.com/1739845/120203657-dd72e000-c21f-11eb-94b1-d446a2c942d6.png" alt="xml" width="350"/> 

## How to exploit XML vulnerability 

### 1. Reading sensitive local files 

The value of an entity can be fetch from external sources like a file, url or any uri by using the keyword `SYSTEM`

<img src="https://user-images.githubusercontent.com/1739845/120168934-56117680-c1f7-11eb-8814-35790ac990df.png" alt="xml" width="350"/> 

This way, you can read the content of a sensitive file like /etc/passwd.  

> ⚠️ Warning : If the content of the external source is similar to an XML syntax, the parse will throw an error

### 2. Server side request forgery 

Basically, it means that we can send request as a server by putting an url as the remote source 

<img src="https://user-images.githubusercontent.com/1739845/120176373-19e21400-c1ff-11eb-981c-5dbfafe35153.png" alt="xml" width="350"/> 

This is called a server side request forgery or SSRF for short

### 3. Using paramter entities to pass url with correct parameter

As we have seen before, you can user parameter entity to fetch information from a local file and then use them as a url parameter

![image](https://user-images.githubusercontent.com/1739845/120199111-c8478280-c21a-11eb-876c-44a6cf33b22f.png)

However, XML specification doesn't allow ssuch a thing. Parameter entity can only be used inside that data type definition.
Nevethelss, there is a bypass to this limitation buy using an external DTD 

<img src="https://user-images.githubusercontent.com/1739845/120202505-90dad500-c21e-11eb-8631-0c17744166ae.png" alt="xml"/> 

Here is an example showing how to use external DTD to fetch data from an external resource 

![image](https://user-images.githubusercontent.com/1739845/120202826-f62ec600-c21e-11eb-94f7-616a4ad93dc5.png)

# XSS (Cross site scripting)

It basically means being able to execute your javascript code inside another website. 

There are many ways to do it. The following game [Xss game](https://xss.pwnfunction.com/warmups/jefff/) let's you play with different use cases 

Here is a breakdown of the usecases that I managed to understand 

## Leverage the eventEmitter functionality to run a script with onload() call 

![image](https://user-images.githubusercontent.com/1739845/120521560-db9a4f80-c3cc-11eb-87df-2f94287b57c6.png)

## Exploit eval() function vulnerability 

eval function let's you evaluate a string just like in bash scripts
