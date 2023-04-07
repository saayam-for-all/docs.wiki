Following is the proposed architecture. 

![Saayam-flow](https://user-images.githubusercontent.com/127868170/230640357-26f0bdd4-6052-42a4-a3f6-0fb331df2d65.png)

We need to support 4 different clients: 
* Web application running from AWS S3 and CloudFront - Available in phase1
* Mobile applications running on both iOS and Android - Available in phase2
* Saayam API - Useful for integration with other volunteer organizations - Available in phase3
* Saayam SDK - Programmatic integration with other organizations - Available in phase4

At the time, we are planning on running all our backend in AWS.

High level flow:

