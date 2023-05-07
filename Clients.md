## Desktop UI

Rekono Desktop UI is another alternative to the traditional web application, but it also needs Rekono backend to perform all operations. The backend URL can be configured using the `VUE_APP_DESKTOP_BACKEND_URL` environment variable in the [.env.production](https://github.com/pablosnt/rekono/blob/main/rekono/frontend/.env.production) file (see [frontend configuration](https://github.com/pablosnt/rekono/wiki/Configuration#frontend)). 
[Rekono Desktop](https://github.com/pablosnt/rekono/wiki/Installation#rekono-desktop) use this Desktop UI, but you can generate your own Rekono Desktop UI for your own Rekono backend:

1. Configure `VUE_APP_DESKTOP_BACKEND_URL` in [.env.production](https://github.com/pablosnt/rekono/blob/main/rekono/frontend/.env.production) to use the proper Rekono backend

2. Install frontend dependencies:

    ```
    # pwd: rekono/frontend
    npm install
    ```

3. Generate installers

    ```
    # pwd: rekono/frontend
    npm run electron:build
    ```

4. Get Rekono Desktop installer from `dist_electron` directory, execute it and follow installation steps

> Desktop UI installers are also generated using a [GitHub workflow](https://github.com/pablosnt/rekono/actions/workflows/desktop-ui.yml)



## Rekono Bot

### Create and configure Rekono Bot

<img width="912" alt="settings" src="https://user-images.githubusercontent.com/69458381/223550288-e03fdf2f-4957-4538-b77a-c327b5fde0bd.png">

1. Create a new Telegram Bot using [@BotFather](https://t.me/botfather) and following this [guide](https://core.telegram.org/bots#how-do-i-create-a-bot)
2. Configure the Telegram Token provided by [@BotFather](https://t.me/botfather) in the [Rekono settings page](https://localhost/#/settings)
3. Rekono Bot will be available in some seconds

### Authentication

Before using Rekono bot, it's needed to link the Telegram chat with a Rekono account, for that, follow the next steps:

1. Execute `/start` command to receive a temporal token from the bot

<img width="663" alt="linkbot" src="https://user-images.githubusercontent.com/69458381/223550393-93c5131d-d0b6-40d0-ba45-5b06cbaaacd6.png">

2. Introduce the temporal token in the [Rekono profile page](https://localhost/#/profile)

<img width="480" alt="linkprofile" src="https://user-images.githubusercontent.com/69458381/223550461-7189c310-7f8d-4cc1-9826-5342b4edefc7.png">

3. Now, the Rekono account is linked with the Telegram chat, so that all Rekono Bot features and Telegram notifications are available

<img width="819" alt="notifications" src="https://user-images.githubusercontent.com/69458381/223550599-859c9290-378d-45ca-9c4e-09e4875ea868.png">

### Usage

After linking a Rekono account with a Telegram chat, the following operations can be executed using the Rekono Bot:

<img width="782" alt="help" src="https://user-images.githubusercontent.com/69458381/223550512-019be8ca-8943-41e6-8e1d-fef5b017aa32.png">



## Rekono API REST

Rekono is based on an API REST that can be used directly to automate operations like execution of tasks or user management. API documentation is available on [Swagger-UI](https://localhost/api/schema/swagger-ui.html) and [ReDoc](https://localhost/api/schema/redoc/).



## Rekono CLI

[Rekono CLI](https://github.com/pablosnt/rekono-cli) is a command line tool that allows the iteraction with Rekono API REST:

<img width="507" alt="224380037-19638197-75dc-457c-b5aa-7dcc1f9d1a4d" src="https://user-images.githubusercontent.com/69458381/236675296-f0f6e3f4-f95e-4c77-9af4-30743650a725.png">

It also can be used as Python 3 library, so that it's possible to create custom Rekono scripts. For example, with the following code it's possible to create a Rekono client to make custom API requests:

```python
from rekono.client.api import Rekono
client = Rekono(url='https://127.0.0.1', token='my secret api token')           # Create Rekono client
response = client.get('/api/tools/1/')                                          # GET request to get tool with ID 1
```

You can install Rekono CLI easily using PIP:

```bash
pip3 install rekono-cli
```

Check all details in [Rekono CLI](https://github.com/pablosnt/rekono-cli) repository.