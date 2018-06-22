
## Make a bucket and copy an image
Open Google Cloud Shell  
`gsutil mb gs://example-bucket-20180621`  
`gsutil cp gs://SOURCE/* gs://example-bucket-20180621`  

List files in the bucket  
`gsutil ls gs://example-bucket-20180621`  

In "Compute Engine" and "Images" create a new image and use a "Cloud Storage file" and select an image from the bucket.  

