### Telegram Bot

You can follow this steps to deploy the Telegram bot:

1. Create a new bot in Telegram using this [guide](https://core.telegram.org/bots#how-do-i-create-a-bot) and the [@BotFather](https://t.me/botfather)
2. The [@BotFather](https://t.me/botfather) will send you an authentication token
3. Configure the token value in the `Settings` page or ask your administrator for doing it.
4. Restart the Telegram bot container (Docker) or the Telegram bot service (CLI).


### Defect-Dojo

You can configure your Defect-Dojo details in the `Settings` page or ask your administrator for doing it. The following properties can be configured:

- Defect-Dojo URL (`/api/` endpoints will be appended to make API requests)
- Defect-Dojo API key to authenticate API requests
- Tag to be assigned to every items created by Rekono in Defect-Dojo
- Product type name of the products created by Rekono in Defect-Dojo
- Test type name related to Rekono executions imported in Defect-Dojo
- Test name related to Rekono executions imported in Defect-Dojo