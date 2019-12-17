# Tools and Software

Following Tools and Software have been used for the digitalisation of the process:

* [Camunda Workflow and Decision Automation Platform](https://camunda.com/)
* [Integromat](https://www.integromat.com)
* [Visual Studio Code](https://code.visualstudio.com)
* [Heroku: Cloud Application Platform](https://www.heroku.com)
* [MySQL](https://www.mysql.com)
* [Mailtrap - Safe Email Testing](https://mailtrap.io)
* [Dialogflow](https://dialogflow.com/)

# Programming Languages

* Java 13.0.0
* Spring Boot
* HTML 5
* CSS 3
* Bootstrap 4
* jQuery 3.4

# Approach

As to not have to constantly log in to the workflow engine, an HTML form has been created for all user tasks. The forms are submitted to the web platform who in turn accesses the workflow engine via the Camunda Java API. Some of the requests are made via the Camunda REST API (most notably the getting of the project data on each form).