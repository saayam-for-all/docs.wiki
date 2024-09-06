## MVP Delivery: Wed, July 31, 2024

### Front End 
Web app in React running from AWS S3
### Backend
AWS API Gateway, Cognito, a few Lambda functions that support MVP operations, AWS EKS on Fargate hosting a few micro services and AWS Arora DB with Postgres flavor.

### Use Cases

* When a non-registered user comes to our site, SaayamForAll.org, show our main landing page explaining what we are and what we do.
* Non-registered users should be able to click Donate button to donate money to our Saayam.org
* If any user is willing to login/join our Saayam.org, they need to click Login button. A popup window allows users with basic authentication supported by Cognito. If this user has already registered with us, he will enter his userid (mostly an email id or WhatsApp phone number) and password. If this user is a new user, he/she will click on Signup button from this popup window.
* Provide Role Based Access Controlled (RBAC) UI i.e. based on user's role - basic user, volunteer, Saayam employee/admin/super admin, we need to show/hide pages and controls.

### New User Registration 
Collect basic information - Email id, WhatsApp phone number, Name and Timezone to start with. Refer to Use Cases doc for the complete use case. Set up multi factor authentication for every user. Once user verifies his intent by confirming from his email or phone, then invoke a Lambda function to add this user to our DB.
* Lambda function will invoke an API on the Volunteer micro service to add this user. 
* Based on users timezone - Europe or Non-Europe, we will add this user in the appropriate DB to support GDPR. We need to honor GDPR rules for storing PII data. All European users will be in Ireland region's DB and all other users will be in N.Virginia regions DB.
### Saayam Request
Once user logs in, the basic user can make a Saayam request for himself/herself or on behalf of another person. 
* API Gateway authenticates each request by checking with Cognito. Authenticated request will invoke a Lambda function.
* Lambda function will invoke an API on Request micro service to process this request.
* Request micro service checks with ML micro service to make sure that this is NOT a fraud request. If it is a genuine request, ML micro service does the necessary language translations. If it is a fraud request, ML micro service adds a record about this request on our AWS S3 for data analytics.
* Request micro service adds an entry into our DB for the genuine request. For fraud case, it returns an error to the caller.
* Request micro service asks Volunteer micro service for the matched volunteers. 
* Volunteer micro service sends a list of 0..N matched volunteers to the Request micro service.
* Request micro service sends to notifications to all the matched volunteers and schedules a N hour reminder. Within this time, if there is NO acceptance from any one volunteer, Request micro service makes a call on AI micro service to generate a text response.
* AI micro service generates a response and returns to the Request micro service. Request micro service returns this response to the requestor.
* Based on the notifications, volunteers need to login and click on Accpet/Deny button to convey their willingness to lead a request.
* When a volunteer accepts to become a lead volunteer, Request micro service sets this user as the lead volunteer for this request.
* Request micro service sends OTP to both the requestor and the lead volunteer. They need to exchange the OTPs during their first handshake.
* Requestor has the option to reject the lead volunteer if he/she is NOT satisfied. Requestor requests for another lead volunteer. Request micro service repeats the above process.
* Lead volunteer tries to get more info from the requestor.
* If needed, lead volunteer requests for N helping volunteers. Helping volunteer selection process is similar to above volunteer matching process.
* If lead volunteer decides to go with voluntary organizations, lead volunteer requests for top N voluntary organizations.
* Voluntary Org micro service sends 0..N voluntary org info to the lead volunteer.
* Lead volunteer gets the contact info for the selected voluntary org. 
* Lead volunteer hands over the requestor to the voluntary org and closes the case.
* Lead volunteer can also request for more info using AI micro service.
* Change of lead volunteer - when lead volunteer decides to drop off for any personal reason, we can promote the first helping volunteer as the lead volunteer and/or ask one of them to become the lead volunteer.
* Support for add/delete of helping volunteers. 
### Request Handling
Each request goes through a workflow as mentioned in our Use Cases doc. At the high level,
* We need to check if this is an authentic request or not
* Try to identify the volunteers (basic users have to be promoted to volunteers) who can work on this case and identify the first few (10 or 20) and send them notifications. Wait for a reasonable time (TBD) and send notifications to the next batch. 
* If we find a volunteer, assign this case to the volunteer and make him the case owner
* If we CANNOT find a volunteer, try to find a volunteer org by checking with Volunteer Org micro service. Try to connect with this requestor with a volunteer org.
* If we cannot find a volunteer org also, then try to do Google or use our AI micro service to show some generated text message (based on user's preference) and ask them to contact their local 911 type of service by providing the contact number (using our micro service).
* Case owner will continue to work on the case until the case is closed.
### Donation Support
Need to take donors to a page where we collect money - one time or at a regular frequency. We need to set this up with our integrators.
### Showing Ads
Need to show ads on the left, on the right and at the bottom our main landing page. We integrate with Google AdSense.



