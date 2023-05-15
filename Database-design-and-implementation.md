# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

We have used MySQL for creating the following database model. We use this for tracking or auditing the emails that are being sent through the API and keeping their records.

## Database design
<We have used MySQL for creating the following database model. We use this for tracking or auditing the emails that are being sent through the API and keeping their records.>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

_We use the JSON type for databases because it allows us to store complex data structures in a single field, making it more efficient and easier to manage. This type is also supported in MySQL, making it a popular choice for web applications. By using JSON, we can avoid the complexity and time-consuming process of creating separate fields for each section of the data, such as 'to', 'cc', and 'bcc' in an email message._

The system consists of three different databases: Recipient Database, Template Email Notification Audit Database, and Template Database.

1. Recipient Database 

* This table contains information about recipients of email notifications. It includes data such as the recipient's name, email addresses, active status, and timestamps indicating when the recipient was created and modified.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|recipient_id|int|NOT NULL|primary key of the table|AUTO_INCREMENT|Primary key|
|recipient_name|varchar(255)|NOT NULL|name of the recipient| | |
|email_addresses|json |NOT NULL|list of email addresses for the recipient| | |
|active|tinyint|NOT NULL|flag to indicate if the recipient is active or inactive| | |
|created_date|timestamp|NOT NULL|timestamp indicating when the recipient was created| | |
|modified_date|timestamp|DEFAULT NULL|timestamp indicating when the recipient was last modified| | |

2. Template Email Notification Audit Database 

* This table records data on the email notifications sent to recipients. It includes information such as the email subject, recipient ID, template ID, and timestamps for when the notification was created and modified. It also includes a request ID for the Simple Email Service (SES).

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|email_notification_audit_id| int(11)|NOT NULL|primary key of the table|AUTO_INCREMENT|Primary key| 
| email_subject|varchar(255)|NOT NULL|subject of the email table|DEFAULT ''|| 
|recipient_id |int | |foreign key referencing recipient table| |Foreign key|
|template_id |int | |foreign key referencing template table| |Foreign key|
| request_id |varchar(150) |DEFAULT NULL|ses request id||| 
|created_date |timestamp  |NOT NULL|||| 
|modified_date |timestamp  |DEFAULT NULL|||| 

3. Template Database 

* This table contains the templates used for email notifications. It includes data such as the template name, body, active status, and timestamps indicating when the template was created and modified. It also includes a field for the subject of the email template.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|template_id|int|NOT NULL|primary key of the table|AUTO_INCREMENT|Primary key|
|template_name|varchar(255)|NOT NULL|name of the template| | |
|template_body|json| |body of the template| | |
|active|tinyint|NOT NULL|flag to indicate if the template is active or inactive| | |
|created_date|timestamp|NOT NULL|timestamp indicating when the template was created| | |
|modified_date|timestamp|DEFAULT NULL|timestamp indicating when the template was last modified| | |
|template_subject|varchar(255)| |subject of the email template| | |

The Recipient Database table contains recipient-related information, such as their unique ID, name, email addresses, and other details. The Template Database table, on the other hand, contains the templates for email messages, including the template ID, template name, body of the template, and other relevant information. The Template Email Notification Audit Database table stores audit logs of sent email notifications, including the email notification ID, email subject, recipient ID, template ID, SES request ID, and other details.

The Recipient Database and Template Email Notification Audit Database tables are linked to the Template Database table through foreign keys. The recipient ID column in the Template Email Notification Audit Database table and Recipient Database table link the two tables, while the template ID column in the Template Email Notification Audit Database table and the Template Database table link those two tables. This structure allows for easy tracking of sent email notifications and ensures that templates and recipients are linked to the correct emails.

:pencil2: *Do not forget to include a diagram presenting the relations*

---

![Database ER diagram (crow's foot) (1)](https://user-images.githubusercontent.com/125926016/233852950-5a424974-396b-4de6-8ed5-da4ea8d633b6.png)

ER diagram that represent relationships among the entities

![er drawio (2)](https://github.com/wink94/email-notification-service/assets/117048443/ef0c48c7-b539-413f-bef7-94ab942db040)

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---




:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database Implementation & WiKi|Kavindu Ravishan|10 hours| 
|Documentation of Database Design & README.md|Windula Kularatne|15 hours| 
|Database Testing Implementation |Achira Hendalage|10 hours| 
|Database Testing Documentation|Sameera Gamage|10 hours| 
|Discussion |Everybody|12 hours| 