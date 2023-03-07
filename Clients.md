## Rekono Desktop

Rekono Desktop is another alternative to the traditional web application, but it also needs Rekono backend to perform all operations. The backend URL can be configured using the `VUE_APP_DESKTOP_BACKEND_URL` environment variable in the [.env.production](https://github.com/pablosnt/rekono/blob/main/rekono/frontend/.env.production) file (see [frontend configuration](https://github.com/pablosnt/rekono/wiki/Configuration#frontend)). Installers configured to use default [Docker installation](https://github.com/pablosnt/rekono/wiki/Installation#docker) (`https://127.0.0.1`) for Linux, MacOS and Windows are available in [release assets](https://github.com/pablosnt/rekono/releases/latest).

Installers for Desktop applications can be generated from source following the next steps:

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

> Rekono Desktop installers are also generated using a [GitHub workflow](https://github.com/pablosnt/rekono/actions/workflows/desktop-applications.yml)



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

WIP. See [Rekono CLI](https://github.com/pablosnt/rekono-cli) repository