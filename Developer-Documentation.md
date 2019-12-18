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

# Infrastructure
![](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/infrastructure.jpg)

# Troubleshooting

Should the app stop working, please check the log files on heroku. Common problems consist of the database taking up too much storage space or too many concurrent connections on the database. The app uses an add-on called JawsDB on the free plan. This mean that the storage capacity is limited to 5 MB and the connection pool to 10.

If there is an error message stating that the user does not have INSERT rights on the DB, this means, that the storage space is taken up.

The error message for too many connections in the log files is straight forward, stating that there are no more connections available.