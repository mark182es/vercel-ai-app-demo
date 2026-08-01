# DEMO Streaming next.js / FastAPI / Vercel

## Getting Started

This is a 2 separated services to generate business ideas.

### Frontend Next.js

This handles the web frontend logic and viewing template written in Typescript

### Backend FastAPI

This handles the API backend with FastAPI endpoints written in Python.

### Deployment

This is deployed on Vercel with fast and easy commands.

- Vercel .

## Requirements

fastapi
uvicorn
openai
fastapi-clerk-auth
pydantic

Now its deployed yo AWS ECR for the container and as a lambda function when its called by the url.

## To deploy again on aws we should create the container from this repo, tag it, login to aws cli and upload it with this steps:

On mac use this to load the .env variables to the console for upload:

```
export $(cat .env | grep -v '^#' | xargs)
```

Then configure the aws:

```
aws configure
```

Then login to aws:

aws ecr get-login-password --region $DEFAULT_AWS_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$DEFAULT_AWS_REGION.amazonaws.com

Then build the container:

```
─ docker build \
  --platform linux/amd64 \
  --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="$NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY" \
  -t consultation-app .
```

Then tag the image:

```
docker tag consultation-app:latest $AWS_ACCOUNT_ID.dkr.ecr.$DEFAULT_AWS_REGION.amazonaws.com/consultation-app:latest
```

Finally push it to ECR:

```
docker push $AWS_ACCOUNT_ID.dkr.ecr.$DEFAULT_AWS_REGION.amazonaws.com/consultation-app:latest
```

After ECR is setup lets create the lambda function:

Create the function and select Container image and browse to the image created.
Note: It's important that the region is the same for both ECR and lambda and also that the region supports lambda Function URL as some Regions dont have that option.

Mark the Function URL option with Auth type -> None and invoke mode -> RESPONSE_STREAM and mantain CORS off as its in the same container.
This is important for the streaming function of the server api.

# Enjoy your app.

## Remember to delete everything after testing so aws doesnt charge you for standby or some bot finds your url.
