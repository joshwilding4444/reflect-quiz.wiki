# Structure

### Backend
Maven project built on EC2 instance using Jenkins, hosted on Tomcat 8 Server.
### Frontend 
Compiled Angular files stored on S3 with Web Hosting.  Angular talks to hosted built Maven Project.

## Initial Setup for S3 Buckets
### Properties
* Static Website Hosting  
  * Use this bucket to host a website
    * (Index Document) - index.html
      * Save
### Permissions
Must enable public to use permissions
* Bucket Policy
  * add public read permissions (code in S3 docs somewhere)
### Integration with Jenkins
Create a new IAM User that only posts to the S3 bucket

User: s3jenkinsUpload

Access Key: AKIAZEKBHYWILTWUCVQA

Sercret Key: A+dXrl9rNDg6K7OJDDoUru1QPXQ239s/xeZ0fF2x

Create a new Jenkins pipeline that takes github branch and automatically uploads to S3 with IAM user permissions.

## Allowing CORS
[S3](https://docs.aws.amazon.com/AmazonS3/latest/dev/cors.html)

## Angular Workflow
[Workflow]()


