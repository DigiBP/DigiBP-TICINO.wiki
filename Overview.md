# **Introduction**

Welcome to the DigiBP-TICINO wiki! This space contains a basic overview and documentation related to the Ticino group project for the FHNW module Digitalisation of Business Processes for AS19.

![Flickr DNA](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Flickr%20DNA.jpg)
Credit: Ernesto del Aguila III, National Human Genome Research Institute, NIH vis Flickr

Group Members:

:see_no_evil: Heide Oller: heide.oller@students.fhnw.ch

:speak_no_evil: Nicolas Rohr: nicolas.rohr@students.fhnw.ch

:hear_no_evil: Tatjana Uffelmann: tatjana.uffelmann@students.fhnw.ch


# **Transgenic Facility**

Transgenic facilities are commonly found in large universities with a focus on basic biological research.  They provide technical expertise and cutting-edge know how which allows scientific researchers to obtain genetically-modified animal models, which in turn are used to further their research aims.  This means these mice may serve as models for human diseases, such as obesity, diabetes, alzheimers, etc. 

![](https://upload.wikimedia.org/wikipedia/commons/0/0b/Fatmouse.jpg)
Image Source: Wikipedia

A typical transgenic facility offers the researcher - hereafter refered to as the customer - with the following techniques:

a.) Transgenic mouse creation through the technically challenging technique known as "micro-injection".  Transgenic models refers to the random addition of a gene into the genome.

b.) Knock-out (KO) mouse generation through the use of CRISPR-Cas9 and zygote electroporation.  A KO model produces an animal that lacks a functional gene.

c.) Knock-in (KI) mouse generation through the use of CRISPR-Cas9 and either micro-injection or zygote electroporation.  A KI model produces an animal where a targetted addition to the genome has occurred.

In addition to the above mentioned services, another core offering of a transgenic facility includes the cryopreservation of embyros and sperm.  This serves the purpose of storing and preserving existing mouse lines, as well as enabling the shipping of these lines.

Employees of these facilities generally fall into the following four roles:

**Unit leader** - Responsible for decisions concerning the future of the unit and ultimately the communication with the researchers, particularly during project planning (at the beginning).
1. Managing the registration system
2. Planning the series (which project is done when)
 * Ordering the mice required for the project in a timely manner
 * Writing a weekly plan for all users to use as reference for the upcoming week.
3. Writing the bills after a project is completed.

**Injection Technician** - Responsible for preparing embryos, injection/electroporation of the embryos, and embryo transfer.  Should enter relevent information into the system:  
1. Number of plug positive females used
2. Number of embryos collected
3. Number of embryos injected
4. Number of embryos transferred

**Molecular Technician** - Responsible for preparing the "injection/electroporation mix" (this could also be provided by a researcher).  Responsible for genotyping service.
1. Calculate and prepare the injection list (excel sheet)
2. Update project information with regards to what exactly was injected (ie injection/electroporation mix)
3. Inform researchers when their samples are ready (e-mail)
4. Update databases with the biopsy information (currently: website, animal facility software and excel list)
5. Communicate with animal caretaker and vet services with regards to sending animals(e-mail and animal facility software)

**Cryopreservation Technician** - Responsible for organising and carrying out all cryopreservation (freezing) projects for embryos and sperm, as well as organising imports and exports and maintaining an overview of the samples in the cryotank.
1. Communicate with researcher regarding the cryopreservation date and organising the mice for that date (Website, e-mail, animal facility software)
2. Organising the imports/exports (e-mail - this is a big area that requires improvement as communication is often unclear and the information not easily accessible)
3. Maintaining and updating the cryotank database (excel file)

**Animal Technician** - Responsible for monitoring and caring for the mice.  Takes the samples which the researcher or molecular technician will analyse.
1. Updates lists (for births)
2. Maintains the animal information on the animal facility software
3. Informs technician if there is any problems with a mouse (abnormalities, sickness, death) (e-mail and animal facility software)
4. Sends the mice (upon request)

# **Empathy Model**

We created an empathy model for the molecular technician to better understand their needs.  We identified the frustration with the various excel sheets, causing redundancies in the employee's work.  In addition, we see that communication with the customer, unit head and animal technician are frequent and could perhaps be improved.  Finally, we identified that customers often contact the unit with general questions, another situation which might be addressed with automation.

![Empathy_Model](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Empathy%20Model.JPG)

# **As Is Model**

![As Is Model](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/transgenic_mice.jpeg)

The model was desigened to reflect the current processes which occur within a transgenic facility.  The four above mentioned roles and their duties were modeled.  Much of the work are manual tasks which could not be digitalized, however there is a large amount of data collection at various points during the project.  What one notices is that there is no single central database for this information.  Instead the users must work with multiple lists to maintain an overview of the project's progress.  Communication with the customer is sporadic and inefficient.  There is no overview of which project is at which stage - the danger thereby being that a project might be forgot or not advance as quickly as possible.  Miscommunication is a concern given the numerous roles and that the flow of information is dependent on the various lists being updated.

# **To Be Model**

In reviewing the as is model, our priority was to consolidate the database to reduce the redundancies in the current data entry model.  The changes implemented will be highlighted in the following sections.

![To Be Model](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/transgenic_mice-tobe.jpeg)

## **Central Database**

To simplify and centralize the flow of information, we desigened a central database to replace the numerous lists which previously documented the information and progress of the projects.  The central database is presented in the BPMN as:

![DB-BPMN](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/DB.JPG)

The database was modeled as follows:

![Database To Be](https://raw.githubusercontent.com/DigiBP/DigiBP-TICINO/master/src/modelling/database.jpeg)

## Customer Registration Form with integrated Chatbot

To allow customers easy registration of their projects, we created an order form.  For questions the customer might have, a chatbot was integrated.  Please see the [User Manual](https://github.com/DigiBP/DigiBP-TICINO/wiki/User-Manual) for further information.

![Herokuapp Order](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/Customer_Website.JPG)

## **Integration of ChatBot to answer questions**

Given the overall manual nature of the transgenic process, we asked ourselves where and if we could integrate any machine learning tools to improve workflow or customer satisfaction.  Given that contact with customers currently occurs mainly though a website, face-to-face meetings, telephone conversations and e-mails, one consideration was that the employees may spend considerable time providing basic information to customers.  We believe that a chat bot intigrated into the website might provide an easy and early source of information for potential customers who have questions about the services offered.  Using Dialogflow, we set up a custom chat-bot.

![Dialogflow](https://www.gstatic.com/devrel-devsite/prod/v0ee3aab4746d30f0d189bec7de9a20f1b6a1e49e000167a7abfdd73e499fffdc/dialogflow/images/lockup.svg?dcb_=0.30339329869970477)
![Intents](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/DialogflowIntents/Slide1.JPG)

## **Feasability of project**

Autoation of the feasability of the submitted projects is implemented using a decision model and notation (DMN) table based on a combination of factors, including the type of project, target background and whether the customer is considered an internal or external user.  The DMN gives three possible results which are modelled in the BPMN such that simple and obviously feasable projects immediately proceed along the pipeline, while projects that are clearly not feasable will trigger an e-mail to the customer informing them of this decision before ending the project.  Given the complex nature of this technique, we have left open that there may be projects which might be feasable, however would need to be discussed with the unit leader before they can proceed.  The hope is that simple projects and projects which are outside the technical capacity of the unit can be automated, saving the unit leader time and effort.

![FeasabilityDMN](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/FeasabilityDMN.JPG)

![FeasablityinBPMN](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/Feasability%20Full.JPG)

## **Defining Project Type**

Further automation was applied to the project to define the type of project, thereby directing it to the employee responsible for that type of project.  This is possbile as we have a specialist, the cryopreservation technician, who is responsible for one well defined subset of projects: embryo cryopreservation and sperm cryopreservation.

![ProjectTypeBPMN](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/Project%20Type.JPG)

![ProjectTypeDMN](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/ProjectTypeDMN.JPG)

## **Biopsy Samples and Notification**

Communication with the customer is primarily prior to the project's initation and following the birth of the animals.  At this time the animal caretaker will take a sample for the customer to use for analysis to determine whether or not the project was successful.  To simplify this process, we have the animal caretaker enter the sample, also known as the biopsy, information into the database.  Our molecular technician previously had to formulate a list and an e-mail to inform the customer, however we intend to have an e-mail automatically generated to inform the customer.  After this, we must wait for a response from the customer.

![AnimalCaretakerBPMN](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/Animal%20Caretaker.JPG)

![BiopsyNotifcationBPMN](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/Biopsy%20Notification.JPG)

## Integromat Order of Reagents and Mice

The order of reagents and the user task of ordering mice was set up using Integromat.  It is a simple webhook which connects to an e-mail response. 

![Integromat-Reagent](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/Integromat-ReagentOrder.JPG)

![Code](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/Integromat-Email-Setup.JPG)![MouseOrder](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/Integromat-Email-Setup-Mouse-Order.JPG)

## Integromat Registration of Cryopreservation Samples

During the cryopreservation process, samples are created, which in turn are stored in liquid nitrogen tanks.  The organization and registration of these samples was not optimal, as samples needed to be manually added and removed. Due to the extreme temperature of the liquid nitrogen tank (-210°C) and the sensitive nature of the samples which would thaw if removed for more than a few seconds, we decided to improve this.  We envisioned a system wherein the samples are stored in barcoded tubes, which can be scanned into and out of the tank.  Integromat was used to read the barcode into the database.

Example of Sample Tube:

![CryoTube](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/CryoTubeQR.JPG)

![Barcodes](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/Integromat-Barcodes.jpg)
![BarcodeCode](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/Integromat-Barcode-Codes.JPG)

## User Tasks

As broadly described in [Developer Documentation](https://github.com/DigiBP/DigiBP-TICINO/wiki/Developer-Documentation), to following HTML forms collect the information from the different tasks following the project initiation.

1. Order Mice

![OrderMice](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/OrderMicePrompt.JPG)

2. Injection Date and Information

![InjectionDate](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/InjectionDataPrompt.JPG)

3. Are there any births?

![Births](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/BirthsPrompt.JPG)

4. Enter Information from Births:

![BirthsInfo](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/BirthDataPrompt.JPG)

5. Information on Samples:

![Biopsies](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/BirthDataPrompt.JPG)

6. E-Mail is sent to customer requesting confirmation that there is a positive sample:

![SamplesMail](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/SamplesEmail.JPG)

7. Confirmation of the Sample:

![ConfirmSamples](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/ConfirmSamplesPrompt.JPG)

8. In case the feasability is not accepted, the Unit Leader will confirm the project:

![Feasability](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/ProjectFeasabilityPrompt.JPG)

9. In case the feasability is not accepted, an e-mail is sent to the customer asking for a meeting:

![MeetingRequest](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/MeetingRequestMail.JPG)

10. In the case of a Cryopreservation project, samples are entered as follows:

![Cryo](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/CryoEnterPrompt.JPG)

11. Thereafter there is a prompt to ensure the series has been validated:

![Validation](https://github.com/DigiBP/DigiBP-TICINO/blob/master/src/modelling/Artefacts/ConfirmValidationPrompt.JPG)

