Page for architectural decisions taken during the course by the project group

## Iteration 1

### 20 January 2026


We decide to use Github for hosting the project repository.

We decide to use branches for each new feature when using Git.

We decide to have code reviews of pull requests made on Github to the repo.

We decide to use Java + Spring Boot and Maven as the build tool.

We decide to use Github wiki for the documentation of the project and architectural decisions.

We decide to use the Google Java style guide for coding conventions in Java. https://google.github.io/styleguide/javaguide.html

We decide to use the Google TypeScript style guide for coding conventions in TypeScript. https://google.github.io/styleguide/tsguide.html

We decide to use a Microservice architecture with some preliminary services: Frontend (TypeScript), API Gateway (Spring cloud gateway), Auth (Java/Spring boot), Applications (Java/Spring boot).

We decide to use Github actions for CI/CD in order to have nice integration with our repo.

We decide to use Heroku for cloud hosting.

We decide to use docker for separation of services.

We decide to use VSCode as the main supported IDE of choice, although members are free to choose other IDEs, granted they need to ensure compatability and ease of use by themselves.

### 21 January 2026

We decide to use postgreSQL for our databases to each service.

We decide to use docker compose to orchestrate the building and starting of docker containers for the services.

We decide to switch to the Modern TypeScript Strict Standard, instead of the Google TypeScript standard, because the latter was not compatible with our versions of ESLint and Prettier.

## Iteration 2

### 26 January 2026

We decide to use AWS to host the deployment since Heroku was not cooperating.

### 28 January 2026

We decide to use Vitest with Happy-DOM, React testing library and Jest-DOM for frontend unit testing.

We decide to split the CI/CD into 3 distinct parts, the frontend CI, the backend CI and the deployment.

We decide to run each CI part on every push to a branch, and the deployment on merges/pushes to main.

We decide to only deploy to AWS, if the 2 CI parts completely pass without issues.

We decide to have a simple post-deployment health check that curls the frontend URL, to check if it gives 200 OK after deployment.

We decide to keep all sensitive data like API-keys and such, in github secrets management.

We decide to use checkstyle for backend service static analysis.

### 29 January 2026

We decide to use Github Pages to host our test coverage reports.

We decide to handle missing usernames by replacing them with emails and handle missing passwords by replacing them with random hashed passwords. A user may reset their password using their email to get access to their account.

## Iteration 3

### 12 February 2026

We decide to use Zod for frontend validation.

We decide to implement saga transactions for the registration of the applicant and recruiter.

We decide to implement a change email and pnr page to handle the missing email and pnr of some persons in the old database.

We decide to use the cross-browser-testing-checklist.md file to test browsers.

## Iteration 4