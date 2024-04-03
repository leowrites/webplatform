# Development 
This is a documentation aimed to onboard developers on how to develop the morPOP full stack application.

## Backend
This is a brief overview of how our the Django project (`morpop`) and one of many Django apps (`job`) is organized. This overview is **NOT** a replacement of a [Django tutorial](https://docs.djangoproject.com/en/5.0/intro/tutorial01/) or [Django Rest Framework tutorial](https://www.django-rest-framework.org/tutorial/quickstart/).


Below is a directory tree where non-job apps are truncated.

```
.
├── morpop/
│   ├── __init__.py
│   ├── settings.py
│   └── urls.py
└── job/
    ├── migrations/
    │   └── *.py
    ├── models
    ├── permissions/
    │   ├── __init__.py
    │   └── permissions.py
    ├── serializers/
    │   ├── __init__.py
    │   └── serializers.py
    ├── apps.py
    ├── tests.py
    ├── urls.py
    └── views.py
```

### Django Project and Django Apps
A Django project is made up of many Django apps. In the case of morPOP, it is made up of the following apps.
- `job`
  - This app contains models and API endpoints for a job submitted by a user.
  - Each job is defined by a job configuration. 
- `job_configuration`
  - This app contains models and API endpoints for a job configuration which is made up of: 
    - `root_param_file`: a root parameter file.
    - `files`: a list of files pointed to by paths in `root_param_file`.
    - `number_of_simulations`: number of times a simulation runs.
  - Keep in mind that the contents to go in job configuration files are fully defined by PanSim C++ software, and **NOT** the morPOP software.
- `simulation`
  - This app contains various results from a simulation (e.g. hazard data rates, health authority data, home community data, and simulation result).
- `users`
  - This app contains models and API endpoints for users and authentication.
  - Authentication is done using JWT (by defining `settings.py`).

### Settings
`settings.py` contains various settings for 
- authentication
- using Django Rest Framework
- using S3

```py
# defines Django Rest Framework and simple jwt apps are used
# for each new app you create, add it under INSTALLED_APPS
INSTALLED_APPS = [
    "rest_framework",             # for using Django Rest Framework
    "rest_framework_simplejwt",   # for using JWT authentication
    "storages"                    # for S3 settings later
    # and many more ...
]

# defines that authentication is performed using JWT
REST_FRAMEWORK = {
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.AllowAny"
    ],
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ],
}

# defines lifetime and JWT access tokens and refresh tokens
SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(days=1),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
}

# for integrating with AWS S3: https://django-storages.readthedocs.io/en/latest/backends/amazon-S3.html
DEFAULT_FILE_STORAGE = 'storages.backends.s3boto3.S3Boto3Storage'

AWS_S3_ACCESS_KEY_ID = env("AWS_S3_ACCESS_KEY_ID")
AWS_S3_SECRET_ACCESS_KEY = env("AWS_S3_SECRET_ACCESS_KEY")
AWS_STORAGE_BUCKET_NAME = env("AWS_STORAGE_BUCKET_NAME")
AWS_S3_REGION_NAME = env("AWS_S3_REGION_NAME")
AWS_S3_SIGNATURE_VERSION = env("AWS_S3_SIGNATURE_VERSION", default="s3v4")

# https://docs.aws.amazon.com/AmazonS3/latest/userguide/acl-overview.html#canned-acl
AWS_DEFAULT_ACL = env("AWS_DEFAULT_ACL", default="private")

AWS_PRESIGNED_EXPIRY = env.int("AWS_PRESIGNED_EXPIRY", default=10)  # seconds
```

If there are any major settings that apply to the entire project `settings.py` is likely where you want to make your changes.

### Developing an App
Here, we briefly walk through the different components of a Django app.

**Note**: In general, directories containing `__init__.py` are [Python packages](https://realpython.com/python-modules-packages/).

An example of an app is the `job` app shown in the file tree above.
- `migrations` defines a list of migration files of the form `<migration_number>_<description>.py`.
  - When you make changes to models (e.g. adding fields, removing fields, etc.), these changes need to be propagated to database schema and applied. This is done using:
    ```sh
    python manage.py makemigrations # generates migration files but does NOT apply them
    python manage.py migrate        # applies migration to change database schema
    ```
- `models` is a Python package containing various entities related to a Django app.
  - It contains classes with various fields to represent database tables.
  - It is best practice to create `<Modal>.py` files and add them to the `__init__.py` file within `models`.
- `serializers.py` defines the input and output JSON serialization of output produced by `views.py`.
  - It is best practice to create `<Sodal>.py` files and add them to the `__init__.py` file within `serializers`.
- `views.py` contains the [class-based view](https://www.django-rest-framework.org/tutorial/3-class-based-views/) implementation of API endpoints and use serializers defined in `serializers.py`.
- `urls.py` defines the API endpoints and link and endpoint to a view defined in `views.py`.
- `tests.py` contains tests written to test various endpoints of the app.

Roughly speaking,
- If there is some business logic that changes, you need to modify `views.py` and likely `tests.py` to test for the new behavior.
- If a backend endpoint is added, removed or modified, you need to modify `urls.py`
- If there is a new schema of data you want to send as response or consume as payload, you need to modify `serializers.py`.

Overall, this is quite standard to other Django development.

## AWS Architecture
We integrate with AWS in the backend either through
- `settings.py`: As seen previously, we defined settings so that static files can be added directly to our AWS S3 buckets.
- [`boto3`](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html): We use the boto3 SDK primarily to
  - Submit jobs to AWS Batch
  - Query status of jobs from AWS Batch
  - Currently, a job instance (i.e. an instance of the `Job` model) also stores a `log_stream_name` field which would be useful to tail logs from AWS Cloudwatch.

![cloud-architecture](deliverables/D3/cloud-architecture.png)

With this said, most of the cloud architecture is managed through Terraform by our partners.

## Frontend

This section will provide an overview regarding the organization of the frontend code within the project. All files regarding frontend deployment are located within the `frontend/` directory. The directory is organized as follows:
```
frontend/
├── node_modules
├── public
│   └── (public assets)
├── src
│   ├── assets
│   │   └── ... various public assets
│   ├── components
│   │   └── ... various component files
│   ├── contexts
│   │   ├── JobResultContext.js
│   │   └── UserContext.js
│   ├── pages
│   │   ├── Dashboard.jsx
│   │   ├── Job.jsx
│   │   ├── JobConfig.jsx
│   │   ├── JobConfigs.jsx
│   │   ├── Login.jsx
│   │   ├── Logout.jsx
│   │   ├── MyJobs.jsx
│   │   ├── NewJob.jsx
│   │   ├── NotFound.jsx
│   │   ├── PageTemplate.jsx
│   │   ├── Profile.jsx
│   │   └── SharedJobs.jsx
│   ├── services
│   │   ├── ApiService.js
│   │   ├── dummyData.js
│   │   └── ... various service files
│   ├── App.jsx
│   ├── index.css
│   ├── index.js
│   └── theme.js
├── .env
├── .env.example
├── .gitignore
└── package.json
```

The description of important files and directories are as follows:
- **`node_modules`**: Contains dependency information, created upon running `npm isntall` within the `frontend/` directory. Ignored by git via `.gitignore`

- **`public`**: This directory contains public assets such as images, fonts, and favicon.ico. These assets are served by the web server directly to the client without any processing.

- **`src`**: This directory contains the source code for the frontend application. It is further organized into subdirectories:
  - **`assets`**: Contains various public assets used in the application such as images, icons, and stylesheets.

  - **`components`**: Houses the custom reusable React components used throughout the application.

  - **`contexts`**: Contains React context providers used for managing global state across components. `JobResultContext.js` caches job result information to improve loading times and `UserContext.js` maintains a user context to facilitate consistent authorization after log in.

  - **`pages`**: Includes the `jsx` files containing components representing the primary individual pages/routes of the application. Each page typically corresponds to a specific URL route. Examples include `Dashboard.jsx`, `Job.jsx`, `Login.jsx`, etc.

  - **`services`**: Contains utility files responsible for interacting with external services or APIs. `ApiService.js` handles communication with the backend API, which the other service files utilize to communicate to the backend. `dummyData.js` might provide mock data representative of backend reponses, useful testing purposes.

  - **`App.jsx`**: The root component of the React application. It orchestrates the rendering of different components based on the application's routing logic. Contains routing logic for serving page components.

  - **`index.css`**: Global styles applied to the entire application.

  - **`index.js`**: The entry point of the frontend application. It initializes the React app and renders the root component (`App.jsx`) into the DOM.

  - **`theme.js`**: Contains theme-related configurations or customizations for styling the application using libraries like Material-UI.

- **`.env`**: Configuration file containing environment-specific variables used in the frontend code. Not committed to version control due to avoid constant rewriting during testing.

- **`.env.example`**: An example template of the `.env` file, providing a reference for required environment variables.

- **`.gitignore`**: Specifies intentionally untracked files to ignore, including `node_modules` directory, build outputs, and environment-specific files.

- **`package.json`**: Metadata file for the frontend application, containing dependencies, scripts, and other project configurations. It's used by npm (Node Package Manager) to manage project dependencies and scripts.

Pages can be created through adding a `jsx` file to the `pages/` directory, afterwards routing must be included in the `app.jsx` file.


### Introduction to Fundamental React Concepts (State)
React's state is a fundamental concept for managing and updating data within components. The current code utilizes very often. State represents the internal state of a component, allowing it to keep track of data that might change over time due to user interactions, network requests, or other factors. By utilizing state, React components can dynamically update their appearance and behavior in response to these changes, providing a more interactive and responsive user experience.

**Understanding State:**
In React, each component can have its own state, which is initialized in the component's constructor using this.state. State should be considered as private to the component and should not be directly modified outside of the component.

**Using State in Development:**
To use state in development, follow these steps:
1. Import dependencies:
```jsx
import React, { useState } from 'react';
```

2. Initialize states:
```jsx
function MyComponent() {
  const [count, setCount] = useState(0);
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  // Other state variables...

  // Component logic...
}
```
3. Accessing State: Access state variables directly:

```jsx
return (
  <div>
    <p>Count: {count}</p>
    <p>User is logged in: {isLoggedIn ? 'Yes' : 'No'}</p>
  </div>
);
```

4. Update state through using its update function:
```jsx
const incrementCount = () => {
  setCount(count + 1);
}
```
### Connect with the backend API
In React applications, interacting with backend APIs is a common task, typically handled within service functions or custom hooks. These functions encapsulate the API calls, providing a clear separation of concerns within the application. This allows components to remain focused on presentation and user interaction, delegating the responsibility of communicating with the backend to dedicated services.

The service layer in a React application is organized into JavaScript modules that contain functions for performing HTTP requests to the backend. This layer acts as an intermediary between the frontend components and the backend server, ensuring that components are not directly tied to the specific details of API endpoints.

To illustrate, let's consider an AuthService that handles user authentication, including a login function. This service would be responsible for sending the username and password to the backend, handling the response, and managing tokens or session data as needed.

```jsx
export default class AuthService {
    static async login(username, password) {
        return await ApiService.post("/api/token/", { username, password })
            .then(res => { return res.data })
            .catch(err => { throw err })
    }
    ...
}
```
In this example, ApiService is a custom wrapper around an HTTP client library (Axios) that configures base URLs, headers, and other common settings. AuthService.login method sends a POST request to the backend with the username and password, expecting to receive authentication tokens in response.
Components can use AuthService to handle login functionality. Here's how you might use it within a login form component:
```jsx
AuthService.login(username, password)
    .then(res => {
        setToken(res.access)
        setStatusLoading(false)
        navigate("/")
    })
```
In this component, AuthService.login is called when the form is submitted. If the login is successful, the user is redirected to the home page, and the token received from the backend is stored for future requests. This separation of concerns makes the code cleaner, easier to manage, and reusable across the application.
