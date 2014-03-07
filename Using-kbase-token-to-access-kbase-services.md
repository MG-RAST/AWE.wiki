If a globus-online token is provided at AWE job submission, awe-clients can use that token to talk to Shock for accessing private data, and the application scripts dispatched at awe-clients can use that token to access other kbase services if the scripts can retrieve the token from an environmental variable named KB_AUTH_TOKEN.

Following is the usage:

1. Submit job with token:

