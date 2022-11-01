## Docker

Execute the following commands in the root directory of the project:

```
docker-compose build
docker-compose up -d
```

If you need more than one tool running at the same time, you can set the number of executions-worker instances:

```
docker-compose up -d --scale executions-worker=5
```

Go to https://127.0.0.1/

> You can check the details in the [Docker](https://github.com/pablosnt/rekono/blob/main/docker/README.md) documentation. Specially, the [initial user](https://github.com/pablosnt/rekono/blob/main/docker/README.md#initial-rekono-user) documentation


## Using Rekono CLI

If your system is Linux, you can use [rekono-cli](https://github.com/pablosnt/rekono-cli) to install Rekono in your system:

```
pip3 install rekono-cli
rekono install
```

After that, you can manage the Rekono services using the following commands:

```
rekono services start
rekono services stop
rekono services restart
```

Go to http://127.0.0.1:3000/

> :warning: Only tested in Kali Linux.  

> :warning: Docker is advised. Only use that for local and personal usage.  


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

    > The database credentials should be configured using environment variables (advised) or the `config.yaml` file. See the [configuration section](https://github.com/pablosnt/rekono/wiki/7.-Configuration) 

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
  
6. Configure Rekono following this [guide](https://github.com/pablosnt/rekono/wiki/7.-Configuration)

7. Initialize the environment:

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
    - Frontend. Only for development environments, for production see the [frontend documentation](https://github.com/pablosnt/rekono/blob/main/rekono/frontend/README.md)
        ```
        # pwd: rekono/frontend/
        npm run serve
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