If a globus-online token is provided at AWE job submission, awe-clients can use that token to talk to Shock for accessing private data, and the application scripts dispatched at awe-clients can use that token to access other kbase services if the scripts can retrieve the token from an environmental variable named KB_AUTH_TOKEN.

Following is the usage:

1. Submit job with token:

job submission API is:

curl -H "Datatoken: $TokenString" -X POST -F upload=@job_script http://<awe_api_url>/job

There is an example job submission script using auth in github AWE repo:

2. Set 


