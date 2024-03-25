# Setup 
Visit the [PanSim GitHub Organization](https://github.com/pansim-org). Most development can be done by only cloning the [morpop-django](https://github.com/pansim-org/morpop-django) repository.

```sh
git clone https://github.com/pansim-org/morpop-django.git
```

This repository contains the code for the backend and frontend.

The 2 other repositories are 
- `morpop-model-deployment`: This repository contains script ran on AWS Batch (a batch processing cloud service). The most relevant files are as follows:
  - `simulation_entry.sh` is the script ran by the Batch job. Environment variables are passed in through the [`submit_job` SDK call](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/batch/client/submit_job.html). See the `environment` under the `containerOverrides` parameter.
  - `data_aggregator.py` is the script that aggregates results of a simulation. This is called in the `simulation_entry.sh` script.
  - `save_data.py` is the script that saves results of a job simulation into the database.
- `tf_aws_pansim_environment`: You can find the Terraform IaC which configures AWS infrastructure here.

# Backend
This section mainly discusses how to set up development environment for the cloud (AWS), backend code, and how to test the backend.

## AWS 
1. Install the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).
2. Get your CLI credentials from [AWS IAM](https://us-east-1.console.aws.amazon.com/iam/home?region=ca-central-1#/users).
   - The clients (likely Nojan) will have to provide you with IAM credentials before you can perform this step.
   - The process of getting your CLI credentials is as follows:
     - Click `users`.
     - Select your username.
     - Click `security credentials`
     - Create an access key for CLI.
3. Go to your terminal and run `aws configure` and provide the region of `ca-central-1`.

As a side note, the Django container's [Dockerfile](https://github.com/pansim-org/morpop-django/blob/main/Dockerfile) does not automatically apply Django migrations. 
- The recommended way to get around this (though we haven't tried it out) is to add 
  ```shell
  RUN python manage.py makemigrations
  RUN python manage.py migrate
  ```
  after the `COPY . /morpop/` line in the Dockerfile.
- Alternatively, one of your members needs to be able to access RDS (speak to Nojan to help configure the network inbound rules to include the IP of your machine) to run these migrations manually.

## Django
There are 2 simple scripts you can run.
```sh
# To set up your environment (you only need to do this once): 
sh startup.sh

# To run the backend:
sh run.sh
```

## Testing during Development
Here are several ways you can test during development.

### Postman
We have a [public Postman workspace](https://www.postman.com/warped-firefly-880683/workspace/morlab/collection/24660292-99ddc27b-f26e-4157-93c8-6887d2ba4b10?action=share&creator=19232920). You may fork the workspace into [Postman on your machine](https://www.postman.com/downloads/) to continue building off of it (since requests cannot be made in public workspaces).

Note that 
- The `{{domain}}` environment variable can be set to `django.dev.pansim.ca` (deployed backend) or `localhost:8000` (local backend).
- You may find the [pre-request script](https://www.postman.com/warped-firefly-880683/workspace/csc301-d2/request/15150521-ff6a148a-8a28-4016-9317-57fcba9dab8e?tab=tests) from a Postman workspace of one of our subteam's deliverable 2 and [an example usage of this pre-request script](https://www.postman.com/warped-firefly-880683/workspace/csc301-d2/request/15150521-37db731b-d1dd-430c-83df-3f9017b6bb24?tab=headers) helpful.
  - This is mainly to avoid copying bearer tokens when testing.
  - These functionalities are not set up in the first public workspace.
 
### Local Database
In production, the backend uses AWS RDS. However, we recommend setting up a local database for testing purposes since a firewall is set up on RDS which makes it harder to test with. As such we recommend creating a test database or using a free database like [ElephantSQL](https://www.elephantsql.com/) for local testing purposes. 

If you are using a test database, it is a **requirement to create and populate an `.env` file** (which should not be pushed to GitHub for security reasons).

```shell
cd morpop-django
touch .env
vim .env
```

Then, copy and paste and fill in the following fields into `.env` which are read in `settings.py`.

```
DB_HOST=
DB_USERNAME=
DB_PASSWORD=
DB_NAME=
DB_PORT=
DEBUG=
```

`DEBUG` is the only field that is not for database purposes but it is helpful to specify whether the Django server displays error.

### Tests
```sh
# To run tests for all Django apps:
python manage.py test
```

Note that all these tests are local in the sense that they do not affect anything on AWS. We did this by adding a checks for `"test" in sys.argv`. See `JobRetrieveDestroyAPIView.retrieve` in `job/views.py`.

## Automatic Formatting
### pre-commit
We use a basic [pre-commit](https://pre-commit.com/) setup for automatic code formatting and style consistency. The hooks we use are specified in `.pre-commit-config.yaml`. We recommand you to follow the basic installation instructions to benefit from automatic code formatting.

# Frontend
This section mainly discusses how to set up the development environment for running the frontend locally.

## Prerequisites

Ensure that the following has been installed:

- Node.js and npm
  - These can be downloaded from [here](https://nodejs.org/en/download/).

## Setup

```sh
# To navigate to the frontend directory:
cd morpop-django/frontend

# To install the dependencies:
npm install
```

## Environment Variables
The environment variables for interacting with backend will  need to be configured for the frontend application to run correctly. An example environment variables file is stored in `/frontend/.env.example`. The example assumes the backend is running locally at `http://localhost:8000`; however, any valid backend URL can be utilized:

1. Rename `.env.example` to `.env`
2. Uncomment the variable `REACT_APP_API_URL`
3. Change the value to the preferred API endpoint for the frontend to call (e.g. use `http://localhost:8000` if running locally on port 8000)

## Running the Application
Once the environment variables have been set up and packages have been installed, the application can be started:

```sh
# To start the application:
npm start
```
This will start the application in development mode and the frontend is accesible through `http://localhost:3000`.
