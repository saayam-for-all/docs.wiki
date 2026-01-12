All our backend implementations are deployed as Lambda functions in our 1.0 MVP. Later on, if needed, we can deploy them as Docker containers in EKS(K8S). We store all our config parameters and secrets in AWS Parameter Store. All our Lambda functions register listeners for listening to any change in these config parameters or secrets. When any config parameter or secret is changed, we follow this process:

EventBridge + SNS + SSM:
- An EventBridge rule detects a change in an SSM parameter.
- This rule triggers an SNS topic.
- The SNS topic is subscribed to by the Lambda function(s), which then receive a notification event.
- The function's handler logic is designed to use this event to reload the configuration from the SSM Parameter Store, ensuring all warm instances have the latest data. 