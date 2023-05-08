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

| API Name           | Endpoint                         | HTTP Method | Description                               |
|:------------------|:--------------------------------|:-----------|:------------------------------------------|
| Notification API   | /                               | POST        | Send notification email                   |
| Notification API   | /                               | GET         | Retrieve all email audit entries          |
| Notification API   | /email-subject/{emailSubject}   | GET         | Retrieve email audit entry by email subject|
| Recipient API      | /                               | POST        | Add recipient                              |
| Recipient API      | /                               | GET         | Retrieve all recipients                    |
| Recipient API      | /{recipientId}                  | GET         | Retrieve recipient by recipient ID         |
| Recipient API      | /{recipientId}                  | DELETE      | Delete recipient by recipient ID           |
| Recipient API      | /{recipientId}                  | PATCH       | Update recipient by recipient ID           |
| Template API       | /                               | POST        | Add email template                         |
| Template API       | /                               | GET         | Retrieve all email templates               |
| Template API       | /{templateId}                   | GET         | Retrieve email template by template ID     |
| Template API       | /{templateId}                   | DELETE      | Delete email template by template ID       |
| Template API       | /{templateId}                   | PATCH       | Update email template by template ID       |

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
![WhatsApp Image 2023-05-07 at 19 06 52](https://user-images.githubusercontent.com/125926016/236938311-7aaa4d58-615d-4e24-ac0d-73ef692efd58.jpg)
![WhatsApp Image 2023-05-07 at 19 07 22](https://user-images.githubusercontent.com/125926016/236938355-b8ddbbce-7b88-4622-a45d-6b775bc01509.jpg)
![WhatsApp Image 2023-05-07 at 19 07 47](https://user-images.githubusercontent.com/125926016/236938370-6f07ae98-c8ee-44f8-a080-cb751f401e62.jpg)
![WhatsApp Image 2023-05-07 at 19 08 22](https://user-images.githubusercontent.com/125926016/236938374-c423554e-5b87-4b1f-98e4-f1a505c1d144.jpg)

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
![Blank diagram](https://user-images.githubusercontent.com/125926016/236939694-ed71a454-861e-4704-8bc4-f76a43cd6c3c.png)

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
