In Saayam For All applications - web app and mobile app - all messages - informational, warning and error messages, should have this format:
SAAYAM-<error code>:<error message>. E.g. SAAYAM-1: New help request creation is successful. Request with ID has been created.

Color codes: Information messages have to be in ****GREEN****, warning messages have to be in **YELLOW/ORANGE** and error messages have to be in **RED** color

Error message: 1. Error code 2. Error message 3. How the end user can resolve this error if this is an end user error 4. If this is a server side error, who to contact to get this error fixed. E.g. SAAYAM-200: New help request creation failed. Request subject contains foul language. Please fix the language and resubmit the request.

All end user facing messages need to support I18N (Internationalization) and L10N (Localization)

We divide the error/message codes into following ranges:
- Front end client codes e.g 0-5999
  - web app codes 0-2999
    - Informational messages 0-999
    - Error messages 1000-1999
    - Warning messages: 2000-2999
  - mobile app codes - 3000 - 5999

- Backend messages codes e.g 6000-9999
 - Lambda function codes 6000-6999
 - Volunteer micro service codes 7000-7999
 - Request micro service codes 8000-8999
 - ML micro service codes 9000-9999




