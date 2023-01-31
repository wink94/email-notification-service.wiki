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
