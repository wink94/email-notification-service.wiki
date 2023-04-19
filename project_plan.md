# **Email Notification Service**

## **Api Overview** 
	
Sending emails in bulk is a super helpful tool for companies and organizations. With this, they can reach lots of people at once and save time compared to sending individual emails. Not only that, but it's also a lifesaver when there's a problem with the system. Quickly getting the word out to the right people can help solve any issues faster and make sure everything is running smoothly.


This is kind of a micro service that can be used in a larger system to communicate among the users under a given template to make the information tacking easy. As an example, the university moodle email service can be implemented using this microservice to streamline the standard usage of the service as well as to handle the mailing system easily by making the process fast.

This API acts as a microservice of a larger system enabling other services in the system can consume thismicroservicee withhighh cohesion and low coupling


This service is used to send emails in bulk, including both to users and to programmers in case of system issues. The service provides the capability to send a large number of emails efficiently and effectively. The specific implementation details and guidelines for using this service are not specified.


## **Main concepts**

This email service is a friendly and effective tool designed to help organizations connect with their audience and drive engagement through personalized email campaigns. With its user-friendly interface and flexible communication capabilities, it's easy for users to create and manage email newsletters. This service can be also used to internally notify other services In the event of a internal system failure.

Architecture Diagram

![Architecture Diagram](./architecutre.png)


## **Related Work**


The main operation in the API described here has some similar operations to the current services like Mailchimp. In this service, the initial task is to pick the template for the email, then adding the content that is required by the user, then select the people who are receiving this set of emails, then sending the email to the bulk receivers.

The options which have been included in the API have the same operations like, selecting or using the template, then adding the message fields, then adding the receiving audience, then sending the emails. This service which has been mentioned in the project can customize the templates too.

In addition to that, These email notification API s are used to send automated emails to users whenever any event occurs in an application. When the basic operations are considered, these events can include new user registrations, order confirmations, requests for password reset, new user log on or payment confirmations. Most of the operations can be done by some notification services but  they are limited to those operations. For example, 
	
1. SendGrid
2. Mailgun
3. Amazon SES
4. Twilio SendGrid EMail API

Can be considered. SendGrid offers features like, email templates, delivery optimizations and email analytics. Mailgun has features like email validation, spam filtering, and sending bulk emails. Then Amazon SES service provides scalable services mostly business oriented. Finally the Twilio SendGrid email API is a cloud based email API and this allows the users to send and receive emails from and to their applications.

All these services are working with interfaces which are used to interact with the email service providers infrastructure. What these APIs do is make things easy and surpass any complexities of managing email servers and filtering spam emails and other user defined tasks related to email services. For example, in an E-commerce web site, if the owner wants to send an email notification to the customers about their purchases or about new products, or even a specific notification when they purchase something, an email notification service can be used to automate that process. Usually, the API service requests an account of the owner and then they provide the API key to operate the service in the web site. Then after integrating the service in the web site, the owner can automate the email service requirements in the web site. In most of the occasions, a set of back end coding should be integrated in the web site back end for these services to work.

