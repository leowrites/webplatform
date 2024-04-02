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
