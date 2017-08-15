# Umbrella SI Journey

Engineering Insights: Leverage IBM Watson and IBM Enterprise Cloud to deliver breakthrough insights with a cognitive approach across the Application Engineering Lifecycle

# Short Name
Orchestration of IBM Data Science Experience(DSX) workflows using Node-RED

# Short Description
Node-RED is used to trigger analytics workflow on IBM Data Science Experience(DSX). A Web User Interface is rendered using Node-RED providing an user interface that trigger analytics workflow on IBM Data Science Experience(DSX).


# Offering Type

Cognitive

# Introduction

The Data Science Experience (DSX) is designed to be used by Data Scientists.  It cannot be used to demonstrate the complete solution with an user interface.
In such a scenario, the approach suggested in this journey uses Node-RED to provide a user interface and help trigger DSX code execution from a web user interface. This gives a complete end to end solution view to the business users and helps appreciate the solution better.

# Author

By [Balaji Kadambi](https://developer.ibm.com/code/advocates/balaji-kadambi/),[Shikha Maheshwari],[Vishal Chahal](https://developer.ibm.com/code/advocates/vishal-chahal/)

# Code

* https://github.com/IBM/node-red-dsx-workflow

# Demo

N/A

# Video

* https://youtu.be/kp8dcM9AKrA

# Overview

In this journey, we show you how to use Node-RED to develop a solution that can help trigger IBM Data Science Experience workflows from a web user interface.

From this journey, the developers will learn how to - 
•	Develop on Data Science Experience using Python Pandas to derive insights on the data.
•	Develop a web user interface using Node-RED. 
•	Trigger execution of Jupyter notebooks code in Data Science Experience using Node-RED.
•	Develop Web UI on Node-RED.

# Flow

![](https://github.com/IBM/watson-document-classifier/blob/master/doc/source/images/architecture.png)

* The documents that require analysis are stored in Bluemix Object Storage. 
* The python code retrieves the document content from Object storage. 
* An event is triggered from the Web UI.
* The event is sent to the python code using web sockets.
* After the python code is executed on DSX, the response is sent to the websocket.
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
The IBM Data Science Experience(DSX) is primarily used by Data Scientists. There is a need for a custom web user interface to demonstrate a complete end to end solution to the end users. 

This journey shows how Node-RED can be used to build a complete end to end analytics solution with minimal programming effort. Node-RED is a tool for wiring together APIs and online services in new and interesting ways. The APIs and online services are available as nodes that can be wired to orchestrate a work flow. It is also a web server where the UI solution can be deployed. It has nodes that support integration with many database services, watson services and analytics services.

As part of the journey, Node-RED has been used to develop a custom web user interface and also orchestrate analytics workflow on DSX.

View the entire [Orchestration of the analytics workflow in IBM Data Science Experience(DSX) using a custom web user-interface built with Node-RED] (https://github.com/IBM/node-red-dsx-workflow) Journey, including demos, code, and more! 

# Links
* [Node-RED](https://nodered.org/docs/): Node-RED is a programming tool for wiring together APIs and online services.
* [Websocket](https://www.websocket.org/: Information and documentation on HTML5 websockets.
* [Python Websocket Client](https://pypi.python.org/pypi/websocket-client): A websocket client for Python.
