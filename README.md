Welcome to the aws-webapp-core wiki!
Purpose: implement core CRUD functions for blog with proper AWS configurations


Plan for this app:
- fastapi+mangum app (+ uvicorn, venv, .sh bash) (Simple CRUD web app + some read-only endpoints)
- cloudformation (figure out how to reference cloudformation created resources in python app)
- CICD pipeline
- s3
- dynamodb
- api gateway (not lambda function URLs) + lambda handler + cloudfront CORS

Other:
- postman

Potential Later
- run-backend.sh
- run-frontend.sh

After:
- add s3 upload form for CRUD create later, for the blog post creation. 

(should not need frontend at all here, unless i want to deploy it on the web)