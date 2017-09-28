# Umbrella SI Journey

Engineering Insights: Leverage IBM Watson and IBM Enterprise Cloud to deliver breakthrough insights with a cognitive approach across the Application Engineering Lifecycle

# Short Name
Orchestration of IBM Data Science Experience(DSX) workflows using Node-RED

# Short Description
A complete analytics solution with a custom web user interface using IBM Data Science Experience and Node-RED. 

# Offering Type

Cognitive

# Introduction

IBM Data Science Experience(DSX) can be used to analyze data using Jupyter notebooks. There is no mechanism exposed by Data Science Experience to trigger execution of the notebook cells from outside. If this capability is added, it is possible to build a complete end to end analytics solution using IBM Data Science Experience that can be demonstrated to business users.
This journey suggests an approach using Node-RED to provide an user interface and help trigger DSX code execution from a custom web user interface. The complete end to end solution view will help business users appreciate the solution as well as provide feedback.

# Author

By [Balaji Kadambi](https://www.linkedin.com/in/balaji-kadambi-1519223),[Shikha Maheshwari](https://www.linkedin.com/in/shikha-maheshwari-b2352921/),[Vishal Chahal](https://www.linkedin.com/in/vishalchahal),[Manjula G Hosurmath](https://www.linkedin.com/in/manjula-g-hosurmath-0b47031)

# Code

* https://github.com/IBM/node-red-dsx-workflow

# Demo

N/A

# Video

* https://youtu.be/kp8dcM9AKrA

# Overview

In this journey, we show you how to use Node-RED to develop a solution that can help trigger IBM Data Science Experience workflows from a custom web user interface.

From this journey, the developers will learn how to:
 * Develop on Data Science Experience using Python Pandas to derive insights on the data.
 * Develop a web user interface using Node-RED. 
 * Trigger execution of Jupyter notebooks code in Data Science Experience using Node-RED.
 * Develop Web UI on Node-RED.

# Flow

![](https://github.com/IBM/node-red-dsx-workflow/blob/master/doc/source/images/architecture.png)

* The documents that require analysis are stored in Bluemix Object Storage. 
* The Python code on DSX Jupyter notebook retrieves the document content from Object storage. 
* An event is triggered from the Web UI.
* The event is sent to the Python code using web sockets.
* After the Python code is executed on DSX, the response is sent to the websocket.
* The UI reads the response on the websocket and displays the results.

# Included components

* [IBM Data Science Experience](https://www.ibm.com/bs-en/marketplace/data-science-experience): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.
* [Bluemix Object Storage](https://console.ng.bluemix.net/catalog/services/object-storage/?cm_sp=dw-bluemix-_-code-_-devcenter): A Bluemix service that provides an unstructured cloud data store to build and deliver cost effective apps and services with high reliability and fast speed to market.
* [Node-RED](https://console.bluemix.net/catalog/starters/node-red-starter): Node-RED is a programming tool for wiring together APIs and online services.

# Featured technologies

* [Python](https://www.python.org/): Python is a programming language that lets you work more quickly and integrate your systems more effectively.
* [Jupyter Notebooks](http://jupyter.org/): An open-source web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.
* [Data Science](https://developer.ibm.com/code/technologies/data-science/): Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.
* [Cognitive](https://developer.ibm.com/watson/): Watson is a cognitive technology that can think like a human.
* [Analytics](https://developer.ibm.com/code/technologies/analytics/): Analytics delivers the value of data for the enterprise.

# Blog
### Title: Demonstrate the power of data science to business users

Data scientists work on data and build analytical models that provide actionable insights that enable businesses to make strategic decisions. 

The benefits of the insights can be seen everywhere:
 - Analysis of shopping trends of users on online shopping platforms to recommend products to users.
 - Predict risk in an insurance business. 
 - Monitor asset health and predict equipment failures in the manufacturing plant. 

The list of benefits from the insights is endless.

A data science project requires continuous feedback from domain experts for success. Customers understand this and want to actively work and collaborate with the data scientist to provide feedback on the insights. For this to happen,the data scientist needs to provide a complete solution view with visualization at every stage to solicit meaningful feedback.

The analytics tools like Jupyter notebooks provides a data scientist a development environment to build models but does not provide support to demonstrate the complete solution with visualization. This journey bridges the gap between data scientists and the business community. This developer journey shows you how to build a web user-interface using Node-RED, and trigger analytics workflow in Jupyter notebooks hosted on IBM Data Science Experience with minimal programming. The complete solution view can be demonstrated to business users at every milestone of the data science project.

View the entire [Orchestration of the analytics workflow in IBM Data Science Experience(DSX) using a custom web user-interface built with Node-RED] (https://github.com/IBM/node-red-dsx-workflow) Journey, including demos, code, and more!

# Links
* [Node-RED](https://nodered.org/docs/): Node-RED is a programming tool for wiring together APIs and online services.
* [Websocket](https://www.websocket.org/: Information and documentation on HTML5 websockets.
* [Python Websocket Client](https://pypi.python.org/pypi/websocket-client): A websocket client for Python.
* [3 Biggest Challenges of a Data Scientist](http://www.kdnuggets.com/2016/02/clicdata-3-biggest-challenges-data-scientist.html)
* [A day in the life od a Data Scientist](http://online.rutgers.edu/resources/articles/a-day-in-the-life-of-a-data-scientist/?program=mi)
