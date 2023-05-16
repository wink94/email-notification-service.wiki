# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand connectedness and/or hypermedia</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is recommended that all your resources are connected (linking to other resources). <strong>Anyhow, you cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 15 points)</strong>
</summary>

<bloquote>
You can get a maximum of 15 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## Resource relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Include a state diagram of your application, with all the application states. Each resource must be an application state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image


</bloquote>

</details>

---

:pencil2: *Draw here your state machine diagram*

![Untitled Diagram (2)](https://github.com/wink94/email-notification-service/assets/123941231/b5d8cc8f-9d5b-4d4f-be83-72de781b6395)

The states of this API implementation is shown in the above. 

Start: This is the initial state of the state machine where the API interaction begins.

Recipient List: This state represents the resource for managing the list of recipients. It supports two actions:

### GET: Retrieves a list of all subscribed recipients.
### POST: Adds a new recipient to the list.

Recipient Item: This state represents a specific recipient item within the recipient list. It supports three actions:

### GET: Retrieves information about a specific recipient using the recipientID.
### PATCH: Updates the information of a specific recipient.
### DELETE: Removes a recipient from the list.

Template List: This state represents the resource for managing the list of email templates. It supports two actions:

### GET: Retrieves a list of all saved email templates.
### POST: Adds a new email template to the list.

Template Item: This state represents a specific email template item within the template list. It supports three actions:

### GET: Retrieves information about a specific email template using the templateID.
### PATCH: Updates the information of a specific email template.
### DELETE: Removes an email template from the list.

Notification: This state represents the action of sending an email notification to subscribed recipients using a specified template. It supports the POST action.

Email Audit List: This state represents the resource for accessing email audit information. It supports two actions:

### GET: Retrieves a list of all email audits.
### POST: Adds a new email audit to the list.

These states and their transitions form a flow that allows for managing recipients and email templates, sending notifications, and accessing email audit information within the email notification API.


---

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


:pencil2: <em>Put the link to your API documentation here</em>

To access the Swagger documentation, click [here](https://github.com/wink94/email-notification-service/blob/template-impl-sameera/html-client-generated/openapi.json).


---

## Justification on Hypermedia Implementation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in this section. Fill this section if your API uses hypermedia</strong>
</summary>

<bloquote>
Declare your chosen mediatype, and provide your reasoning for choosing that mediatype. For each custom link relation defined in your API's namespace, explain why it was needed (i.e. why there wasn't a suitable relation in the IANA standard). Explain how Connectedness is achieved in your API.
</bloquote>
</details>

---

:pencil2: <em>Write your text here </em>

For hypermedia, since there is not as much support in JavaScript as in Python, we have used a custom implementation. However, we have used it and we have made it similar to Mason format which was discussed in the exercies.

Some of the reasoning behind selecting this kind of format are:
* Based on json format which is easy to comprehend.
* It was already introduced in the course material
* It has error-handling capabilities

|**Task** | **Student**|**Description**|
|:------: |:----------:|:----------------:|
|template-self|[http://localhost:3031/v1/notification/email/template/1"](http://localhost:3031/v1/notification/email/template/1%22)|Getting a single template item|
|template-collection|[http://localhost:3031/v1/notification/email/template/"](http://localhost:3031/v1/notification/email/template/1%22)|Getting all templates|
|recipient-self|[http://localhost:3031/v1/notification/email/recipient/1"](http://localhost:3031/v1/notification/email/recipient/1%22)|Getting a single recipient item|
|recipient-collection|[http://localhost:3031/v1/notification/email/recipient/"](http://localhost:3031/v1/notification/email/recipient/1%22)|Getting all recipients|


---

## Resources allocation 
|**Role** | **Reference URL**|**Description**|
|:------: |:----------:|:----------------:|
|Resources implementation|Kavindu Ravishan|10 hours| 
|Implementation|Achira Hendalage|10 hours| 
|Documentation & implementation |Sameera Gamage|20 hours| 
|Discussion |Everybody|5 hours| 