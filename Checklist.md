# User UI

- [x] Upload a new image
- [x] Pre-compute transformations and upload it on S3
- [x] View a page with thumbnails of all their images
- [x] View a specific image and all its transformed versions

# Manager UI
- [x] List workers, and their CPU utilization
- [x] Option for manually growing the worker pool
- [x] Option for manually shrinking the worker pool
- [x] Auto-scale: CPU threshold to grow the worker pool
- [x] Auto-scale: CPU threshold to shrink the worker pool
- [x] Ratio by which to expand the worker pool
- [x] Ratio by which to shrink the worker pool
- [x] Option to delete all data in S3 and in the database

# Requirements
- [x] All images should be stored in S3
- [x] Store information about user account and images owned by user
- [x] Provide a welcome page that let returning usrs log into their account
- [x] Enable new users to create a new account
- [x] Application should monitor the load on its pool of workers using Cloudwatch
- [x] Use only m1.small instances
- [x] Use EC2 load balancing to distribute requests among workers
- [x] Application should use AWS load balancing API to add and remove workrs from load balancer
- [x] Testing: should conform to a certain convention
- [x] Use load generator to generate network traffic
- [x] Password protect the functionality of the manager UI
- [x] Store the user and password of manager UI as parameters in `web.xml`

# Send to TA
- [x] Description of the general architecture of your application
- [x] Instructions for starting the application, including details on any AMI(s)
- [x] Any required credentials
- [x] Anything else that is needed to understand your code and how it works