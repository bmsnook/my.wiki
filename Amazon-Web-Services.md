## Authenticate to AWS  
`aws configure`  

**Reference:**  
https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html  

## Rename an S3 bucket  
**Don't use any periods in bucket names, or Amazon's SSL/TLS certs won't work!**  

Install awscli locally on CentOS  
`yum install -y awscli`  
Install awscli locally on Ubuntu  
`apt-get install -y awscli`  

Make a new bucket  
`aws s3 mb s3://[new-bucket]`  

Synchronize the old bucket to the new one  
`aws s3 sync s3://[old-bucket] s3://[new-bucket]`  

**Verify that the new bucket works! Verify ownership/permissions/access are the same (use the web interface to S3).**  
**TEST**

Remove the old bucket  
`aws s3 rb --force s3://[old-bucket]`  