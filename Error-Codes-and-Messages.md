In Saayam applications - web app and mobile app - all messages - whether it is a positive or negative/error message, should have this format:
SAAYAM-<error code>:<error message>. E.g. SAAYAM-1201: New help request creation is successful. Request with ID has been created.

We divide the error/message codes into following ranges:
- Front end client messages
- Backend messages

All end user facing messages need to support I18N (Internationalization) and L10N (Localization)


0-1000 - reserved for front end
1000-2000 is backend
1000-1200 - volunteer micro service
    1000-1100 - is for positive use case
    1001 - User record insertion is successful.

    1100-1200 - for error use cases
    1101 - User record insertion has failed - Reason: 
