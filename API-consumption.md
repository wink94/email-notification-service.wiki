# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
:pencil2: *Write here your application description*

---
The Email notification service API is a crucial tool for organizations seeking to communicate with their customer base effectively. This API enables companies to send bulk emails, which is an efficient way to keep customers informed and improve their experience. The Email notification service is a microservice that can be integrated into a larger system, such as the university Moodle email service, to streamline the communication process and simplify information tracking.

The Email notification service provides high cohesion and low coupling, enabling other services in the system to consume it efficiently. With this API, organizations can quickly send emails to their users and programmers in case of system issues. The service ensures that a large number of emails are sent efficiently and effectively, saving time and enhancing productivity. The Email notification service API is flexible, and its specific implementation details and usage guidelines are not restricted, allowing organizations to customize it as per their needs.

We are using RESTful API to manage recipient data, template data. All the resources have REST endpoints for GET, POST(add), DELETE, and PUT(edit) functionalities.

Application provides facility for employees to access their data, apply for leaves and modify selected fields.

Client features only support for Admin now.

The below table specifies the API resource/s that cover the client.

| Usecase           | Resource url                         | Supported Methods |
|:------------------|:--------------------------------|:-----------|
| Create recipient   | v1/notification/email/recipient/ | POST | 
| Modify/delete recipient   | v1/notification/email/recipient/{recipientID} | PUT, DELETE | 
| Retrieve all recipient  | v1/notification/email/recipient/   | GET         | 
| Create template| v1/notification/email/template/ | POST | 
| Modify/delete template| v1/notification/email/template/{templateID} | PUT, DELETE | 
| Send a Notification | v1/notification/email/push-notification | POST | 
| Retrieve all email audits | v1/notification/email/push-notification | GET, POST | 

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---


:pencil2: *Draw your diagram here including a discussion of use cases*

---
![Blank diagram (4)](https://github.com/kravishan/API-Ninjas-UI/assets/125926016/e3e838a4-89ff-4ecc-9dc0-06deb321ea5e)



## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

---
![WhatsApp Image 2023-05-07 at 19 06 52](https://github.com/kravishan/API-Ninjas-UI/assets/125926016/dc7ad5f8-d794-4118-a24c-e262ead69ef4)
![WhatsApp Image 2023-05-07 at 19 07 22](https://github.com/kravishan/API-Ninjas-UI/assets/125926016/fd7f3aeb-4b21-4689-985d-191d791627b5)
![WhatsApp Image 2023-05-07 at 19 07 47](https://github.com/kravishan/API-Ninjas-UI/assets/125926016/deb7cf5f-44cb-43aa-8fd8-9521783ebb04)
![WhatsApp Image 2023-05-07 at 19 08 22](https://github.com/kravishan/API-Ninjas-UI/assets/125926016/f9fd847e-92cb-426b-94c4-61a8b8a4eb3d)

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

## Client implementation
![Blank diagram (2)](https://github.com/kravishan/API-Ninjas-UI/assets/125926016/9aa03589-f931-4a8b-a6d2-09134e96b62e)

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

---


# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

:pencil2: *Write your description here*

---
For our email notification service, we utilized Amazon Web Services (AWS) as our cloud service provider. Specifically, we made use of two AWS services as Auxiliary Services - Amazon Cognito and Amazon SES.

Amazon Cognito was used for authentication and user management. We used it to securely authenticate users who needed to access our email notification service, and to manage user accounts and permissions. This ensured that only authorized users could access and use our service, and that their personal data was kept secure.

Amazon SES (Simple Email Service) was used for sending email notifications to our users. We integrated our email notification service with Amazon SES to send emails to our users reliably and securely, and to ensure that the emails were delivered to their intended recipients. Amazon SES provides a scalable and cost-effective way to send email notifications, and we were able to leverage this service to provide a reliable and efficient email notification system for our users.

We used AWS Lambda to cache the email audit entries retrieved from the database. This allowed us to reduce the response time for subsequent requests and avoid making unnecessary database calls. We leveraged the power of Lambda's automatic scaling feature to ensure that our caching layer was always available and responsive, even during times of high traffic.

By leveraging the power and capabilities of these two AWS services, we were able to build a robust and secure email notification service that met the needs of our users.

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*

---
![Blank diagram (1)](https://user-images.githubusercontent.com/125926016/236940271-5825574e-e20f-4cf8-856d-acc99b16d5c2.png)

|**Request** | **Method**|**Response**|**Response Data**|
|:------: |:----------:|:----------------:|:----------------:|
|genarete notification data|GET|notification json| json notifications |


## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Implementation|Kavindu Ravishan|| 
|Implementation|Windula Kularatne|| 
|Implementation|Achira Hendalage|| 
|Implementation|Sameera Gamage|| 
