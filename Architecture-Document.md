## Overview:

“Saayam for all” aims to help people who make requests in different categories. Registered volunteers can pick up on the requests and work accordingly.  

## Components:
### 1.	Frontend (UI Layer):

**Signup Page:**

The signup page allows users to register with the system using the standard signup page or using Single Sign-on (SSO). Currently, the system supports Facebook and Google. The standard sign-up page contains the user’s First and Last names, Email, Phone number, Country, and Password. The Cognito will send an OTP for the registered phone number. This OTP can used to set the password for the account. Name, Email, and Phone number are utilized by the AWS Cognito – user pool to register the user into the system. The country is utilized to choose the database whether the user belongs to Europe or non-Europe. Email can exist in either one of the databases even though we may try to register the email with a different phone number.  Registering the existing email id with a new phone number can be done by sending an email request to the administrator. (Enhancement. There is no page exists for this).

**Login Page:**

The login page allows users to logging in using a registered email id and password. Also, simultaneously it will allow you to logging in using Single Sign-on (SSO) credentials like Facebook and Google. 

**Error Handling**:  (Enhancement)

Must through the error label when

•	 Entering the wrong password or email.

•	 Missing password and/or email.


### 2.	Backend (API Layer):

Authentication API:

Endpoint:  

Response Payload:
{
Username: …
password: ….
}


Security Considerations:

Password:

Token:

Two-Factor Authentication:






Flow Diagram:




Technical considerations:



User Journey:
