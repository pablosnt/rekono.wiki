## Docker

Execute the following commands in the root directory of the project:

```
docker-compose build
docker-compose up -d --scale executions-worker=5
```

Go to https://127.0.0.1/

> Default credentials are `rekono:rekono`. For security reasons, **password should be changed** the first time you access the account. Moreover default user details can be changed using [environment variables](https://github.com/pablosnt/rekono/wiki/Configuration#docker).

> The number of workers can be changed using `--scale` option. The number of `executions-worker` determines the number of tools that could be executed at the same time.



## From Source

1. Install the required technologies:
    - Python 3 & PIP
    - Node & NPM
    - Vue
    - PostgreSQL
    - Redis

2. For Kali Linux environments, you need to install the following dependencies:

    ```
    sudo apt install libpq-dev python3-dev
    ```

3. Create the `rekono` database. You can do that with `pgAdmin` or with the following commands:

    ```
    create user <db username> with encrypted password '<db password>';`
    create database rekono;
    grant all privileges on database rekono to <db username>;
    ```

    > The database credentials should be configured using environment variables or the [config.yaml](https://github.com/pablosnt/rekono/blob/main/config.yaml) file. See the [configuration section](https://github.com/pablosnt/rekono/wiki/Configuration#backend) 

4. Install backend requirements:

    ```
    # pwd: root directory
    pip3 install -r requirements.txt
    ```

5. Install frontend requirements:

    ```
    # pwd: rekono/frontend
    npm install
    ```
  
6. Configure environment following this [guide](https://github.com/pablosnt/rekono/wiki/Configuration#backend)

7. Initialize the database:

    ```
    # pwd: rekono/
    python3 manage.py migrate
    python3 manage.py createsuperuser
    ```

8. Deploy the Rekono services:

    - Backend
        ```
        # pwd: rekono/
        python3 manage.py runserver
        ```

    - Frontend for development environments
        ```
        # pwd: rekono/frontend/
        npm run serve
        ```

    - Frontend for production environments
        ```
        # pwd: rekono/frontend/
        npm install -g serve
        npm run build
        serve -s dist
        ```

    - RQ workers
        ```
        # pwd: rekono/
        python3 manage.py rqworker --with-scheduler tasks-queue
        python3 manage.py rqworker executions-queue
        python3 manage.py rqworker findings-queue
        python3 manage.py rqworker emails-queue
        ```

    - Telegram Bot
        ```
        # pwd: rekono/
        python3 manage.py telegram_bot
        ```

9. Go to http://127.0.0.1:3000/



## Rekono CLI

:warning: Installation and services management features will be removed from [rekono-cli](https://github.com/pablosnt/rekono-cli) in the next release. This installation method has been deprecated because it's difficult to mantain, it's unstable because sometimes some errors occur in some machines and it deploys a debug version of Rekono frontend that is a bad and insecure practice. Rekono will offer new installation method for local environments soon.