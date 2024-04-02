# Deployment
- The frontend is currently deployed at [https://morpop-pansim.vercel.app/](https://morpop-pansim.vercel.app/).
- The backend is currently deployed at [https://django.dev.pansim.ca/](https://django.dev.pansim.ca/)

## Backend Deployment
- The cloud infrastructure is fully managed by PanSim, and automated deployment is already set up in the partner's repository.
- Thus, no additional work is needed to be done for future developers in terms of deployment.

## Frontend Deployment
The decision to deploy the frontend on Vercel was made based on several key factors:
- **Efficiency**: Vercel offers a streamlined development and deployment process, facilitated by its user-friendly CLI (Command Line Interface).
- **Economic Viability**: Vercel provides cost-effective solutions, including free tiers, which are advantageous compared to alternative platforms.

Here are the instructions to deploy on Vercel.
1. Navigate to [https://vercel.com/](https://vercel.com/) and create an account.
2. In the command line, install Vercel CLI using `npm i -g vercel`.
3. Login to your Vercel account from the command line using `vercel login`.
4. Navigate to the frontend directory (`cd frontend`) and create a `.env` file with the following `REACT_APP_API_URL=https://django.dev.pansim.ca`.
5. The frontend can be deployed by running the following command from the frontend directory and following the instructions onscreen to create a new project and deploy the code using `vercel`.

Note that Vercel should automatically detect `Create React App` so it should be fine to use the default options.
