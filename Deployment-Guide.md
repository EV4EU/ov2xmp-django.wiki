# Introduction
The `o2xmp-django` repository is the main module of the O-V2X-MP that implements all the OCPP functionalities of the platform. In summary, the module consists of the following microservices:

- The CSMS service (ov2xmp-csms), which runs the OCPP server using the sanic web framework.
- The daphne web server (ov2xmp-daphne), which serves the Django system.
- The celery worker (ov2xmp-celery), which receives and executes tasks asynchronously.

The microservices utilise the same source code of Django. The services can run either directly from the source code, as separate python instances on a Linux machine, or as docker containers that use the same docker image (ov2xmp-django).


# Deployment

All the above microservices utilise the same source code of Django. The services can run either directly from the source code, as separate python instances on a Linux machine, or as docker containers that use the same docker image (`ov2xmp-django`).

## Deploy O-V2X-MP from source code

> Please note that steps 1-6 are executed only once, when deploying to a new VM. However, since migrations must be included in the source code, it is suggested to execute `python manage.py migrate` each time pulling new source code from the repo. Moreover, `python manage.py makemigrations` must be executed each time there is a change in the Django models.

1. Clone the project (skip this step if you have already cloned `ov2xmp-django` as git submodule of `ov2xmp`)

    ```shell
    git clone https://gitlab.trsc-ppc.gr/ev4eu/ov2xmp/ov2xmp-django/
    ```

2. Inside the `ov2xmp-django` folder, create a Python virtual environment:

    ```sh
    cd ov2xmp-django
    python3 -m venv venv
    ```

3. Install the build dependencies for the `python-ldap` library. Then, activate the environment and install the python requirements:

    ```sh
    apt install gcc libldap2-dev libsasl2-dev ldap-utils python3-dev
    source ./venv/bin/activate
    (venv) pip install -r requirements.txt
    ```

4. If `.env-local` does not exist, create it by copying the `.env-local_template`:

   ```sh
   (venv) cp .env-local_template .env-local
   ```

5. Define the environment variables in `.env-local`, and load the file to configure `ov2xmp-django`:

    ```sh
    (venv) export $(xargs <.env-local)
    ```

6. Make Migrations and Migrate:

    ```sh
    (venv) python manage.py makemigrations
    (venv) python manage.py migrate
    ```

7. Create a superuser, if it does not already exist:

    ```sh
    (venv) python manage.py createsuperuser
    ```

8. Open a new tmux session:

    ```sh
    (venv) tmux
    ```

9.  Inside the tmux session, activate the environment, load the environment variables, and run the daphne server in development mode:

    ```sh
    source ./venv/bin/activate
    (venv) export $(xargs <.env-local)
    (venv) python manage.py runserver 0.0.0.0:8000
    ```

    Detach from the tmux session, by pressing `CTRL + B` and `D`.

10. Open a new tmux session by issuing the `tmux` command. Inside the new tmux session, activate the environment, load the environment variables, and start the Sanic webserver:

    ```sh
    source ./venv/bin/activate
    (venv) export $(xargs <.env-local)
    (venv) sanic csms:app --host=0.0.0.0 --port=9000 --reload
    ```

    Alternatively, if you need to record the CSMS logs to a file, issue the following instead:

    ```sh
    (venv) sanic csms:app --host=0.0.0.0 --port=9000 --reload 2>&1 | tee ./logs/central_system_output-3.log
    ```

    Detach from the tmux session, by pressing `CTRL + B` and `D`.

11. Open a new tmux session by issuing the `tmux` command, and start the Celery worker:

    ```sh
    source ./venv/bin/activate
    (venv) export $(xargs <.env-local)
    (venv) celery -A ov2xmp worker -l info
    ```

    Detach from the tmux session, by pressing `CTRL + B` and `D`.

### Build the `ov2xmp-django` docker image locally

```sh
cd ov2xmp-django
docker build -t ov2xmp-django:latest .
```