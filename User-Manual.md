# Start the Process
Because the process is started as soon as a customer orders a mouse, [an order form](https://digibp-ticino.herokuapp.com/index.html) is offered on the platform. Should any questions arise during the filling out of the form, a chat bot is offered to answer frequently asked questions. After the form has been submitted, the process starts and automatically decides, whether the ordered request is feasible, whether it needs some clarification or whether it is not possible.

# "Need-to-be-reviewed" Requests
If the request needs some clarification, a mail is sent to the customer to set up an appointment with the unit leader. After the meeting the Camunda platform sends a mail to the unit leader which contains a link to a web-page where the project feasibility can be definitively set.

# Refused Requests
Should the request be refused by the platform, an e-mail will be automatically sent to the customer with the rejection of the project.

# Cryopreservation Projects
If the customer wishes for a cryopreservation project the subprocess "Cryopreservation" is automatically started. The cryopreservation technician enters all the required data into a form he receives via e-mail which is then saved in the database and a QR code is generated for each tube. Once the validation of the process has taken place, the technician only needs to confirm the validity and the process is completed.

# Transgenic Mice Projects
If the customer wishes for transgenic mice, then the necessary reagents to complete the project are automatically ordered. Once they have arrived, surrogates for the transgenic mice have to be ordered by the head of unit. An e-mail with the order form will be sent to the responsible person.
After each step that needs the data updated, the responsible person of doing so will receive an e-mail containing the necessary forms to update the data.
Once the samples have been taken and sent to the customer, their correctness has to be confirmed. For this purpose a mail is sent to the customer with a link to the location, where the samples can be confirmed. Once this step is complete the mice will be sent to the customer, the project data updated in the database and the project is completed.

