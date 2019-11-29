1. Create the main infrastructure: `npm run terraform:infrastructure`
2. Build the production variant of the Docker images: `npm run build:prod`
3. Push them to ECR: `npm run util:docker-compose-push`
4. Deploy the Docker services to the AWS infrastructure (from ECR to ECS): `npm run terraform:services`