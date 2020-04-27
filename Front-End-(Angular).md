# Initial Setup for S3 Buckets
S3 Buckets: 
AngularProject/dist/AngularProject
> Properties -> Static Website Hosting -> Use this bucket to host a website -> 
     >
> (Index Document) - index.html
      Save
>
Must enable public to use permissions
> Permissions -> Bucket Policy -> add public read permissions (code in S3 docs somewhere) >

## STRUCTURE
Backend: Maven project built on EC2 instance using Jenkins, hosted on Tomcat 8 Server.
Frontend: Compiled Angular files stored on S3 with Web Hosting.  Angular talks to hosted built Maven Project.

