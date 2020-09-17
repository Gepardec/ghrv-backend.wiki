# GitHub Repo Views Backend (ghrv-backend)
Welcome to the ghrv-backend wiki! This project is the backend part of the GitHub Repo Views application.

# General
This part of the application aims to fetch view details from the GitHub REST API to provide the developers of Gepardec with an insight about their public repositories. This insight of views consists of total and unique views (you can read more about that [here](https://developer.github.com/v3/repos/traffic/)). 

## Problem
The problem with the GitHub API is the fact that it only returns view data of the past fortnite, beginning with the current day. 

## Solution
To solve this issue, the team uses a cron job that fetches the view data daily and persists it.

## Goal
The aim of this application is to improve the developers' knowledge about the serverless programming paradigm using AWS Lambda as provider.

## Reasons
The reasons the team is using AWS lambda are the following:
- Learning new paradigm/architecture
- Learning the AWS platform and its services (Lambda, API Gateway, DynamoDB, Systems Manager, et al.)
- Pay what you run. Lambdas do not run 24/7, but only when they are requested.<br>AWS bills every 100ms a function has been running until it is fully executed.

# Implementation
## Database
The database is a Dynamo DB instance provided by AWS.<br>
The team decided to use this data store as it is:
- Cheap
- Flexible
- Fast

## Serverless functions
A framework called [Serverless](https://www.serverless.com/) is used in this project as it allows easy deployment of AWS Lambda functions by configuring a so called `serverless.yml` file. This file contains the database privileges, staging information, variable parameters (e. g. TABLE_NAME) and references to secrets.

There are two lambda functions:
- One cron job for persisting the GitHub view data every day at a specific time into the DynamoDB instance.<br> However, the current day is not saved as the data can change during the day. Only the view data of yesterday and before is stored.<br>This function makes use of a personal access token (see [here](#sec_secrets)). Also, this Lambda function can only be called by AWS, since it is not assigned to an API Gateway, hence has no URL.
- One Node.js/Express.js REST API that is configured to be a single proxy lambda function.

# Release management
## Stages
The project follows this staging strategy:
- Pushes to **master** are deployed to **prod** stage on AWS.
- Pushes to **develop** are deployed to **develop** stage on AWS.
- Feature branches are first tested locally using  the`sls-offline` plugin and are then tested on AWS (developer specific stage).

## Branches
- There is a master branch and a `stat` table in DynamoDB, containing the production data.
- There is also a develop branch, that is used to test the develop branch before merging into master. This develop branch uses a table `stat-develop`, that is in sync with the production data.
- By using the `serverless offline plugin` (configured in `serverles.yml`), one can debug lambdas locally. By providing the `TABLE_NAME` parameter (see `.travis.yml`) the developer can choose whether to use the prod table (`stat`) or the develop table (`stat-develop`).
- Finally, before merging a feature into develop, we often use `sls deploy --stage <<DeveloperName>>` AFTER testing and debugging locally with `sls offline`, to keep the develop stage on AWS pristine and check out everything before merging into develop branch.

## CI/CD
For automated deployment the team uses Travis CI.

## Secrets <a name="sec_secrets">
Since fetching repository view data from the GitHub REST API requires a [personal access token](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token), (not to be confused with each repos' [GITHUB_TOKEN](https://docs.github.com/en/actions/configuring-and-managing-workflows/authenticating-with-the-github_token)), a token with following privileges was generated:
- repo>public_repo
- admin:org>read:org

After the generation, you should copy and store the value of the token somewhere safe, since you can not view it again. For this, we used the so called `AWS Systems Manager`. In the menu item `Parameter Store` one can create environment variables that can be referenced from all over AWS. From there create a parameter with the type of `SecureString`.

In the `serverless.yml` file the parameter is referenced with `${ssm:/GH_TOKEN~true}`. The true flag tells the serverless framework to decrypt the value to make use of it for the REST API.

Furthermore, to make the Travis build work, you must provide `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` under Travis secrets.

# Final notes
Since there are two stages (prod, develop) on AWS, there are two cron jobs running that fill the prod table (stat) and the develop table (stat-develop) with data each respectively.