### Build production image locally for test

```
$ docker compose -f docker-compose-prod.yml build
```

The actual build/deployment of production image will be handled by the Jenkins.\
To test production image locally, docker-compose-prod.yml must be updated in one of two ways.\
One way is to mount .env file to appropriate location similar to how it's handled in docker-compose.yml.

```
volumes:
  - .env:/app/cul-it/bcl-up_server-webapp/.env:ro
```

The other way is to provide AWS credentials via environment section.\
This will result in rake task setup_env:fetch to download rails env file from S3 bucket.\
This is how it will get the rails env file in the cloud.

```
environment:
  - AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
  - AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
  - AWS_DEFAULT_REGION=us-east-1
```

<strong>DON'T PUSH UPDATE TO docker-compose-prod.yml WITH AWS CREDENTIALS!</strong>
