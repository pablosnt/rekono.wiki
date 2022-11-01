You can configure Rekono using two main methods: `config.yaml` file and environemnt variables. The properties will be obtained in the following priority:

1. From environment variables
2. From configuration file. You can use the `config.yaml` as template
3. Default value

Rekono supports the following properties:

|Environment Variable|Configuration Property|Default Value|Description|
|--------------------|----------------------|-------------|-----------|
|`REKONO_HOME`|N/A|`/opt/rekono` or where the source code lives|Path to the Rekono home|
|`RKN_FRONTEND_URL`|`frontend.url`|`http://127.0.0.1:3000`|URL used to include links to the Rekono frontend in the notifications|
|`RKN_DB_NAME`|`database.name`|`rekono`|Database name|
|`RKN_DB_USER`|`database.user`|N/A|Database user|
|`RKN_DB_PASSWORD`|`database.password`|N/A|Database password|
|`RKN_DB_HOST`|`database.host`|`127.0.0.1`|Database host|
|`RKN_DB_PORT`|`database.port`|`5432`|Database port|
|`RKN_RQ_HOST`|`rq.host`|`127.0.0.1`|Redis Queue host|
|`RKN_RQ_PORT`|`rq.port`|`6379`|Redis Queue port|
|`RKN_EMAIL_HOST`|`email.host`|`127.0.0.1`|SMTP host|
|`RKN_EMAIL_PORT`|`email.port`|`587`|SMTP port|
|`RKN_EMAIL_USER`|`email.user`|N/A|SMTP user|
|`RKN_EMAIL_PASSWORD`|`email.password`|N/A|SMTP password|
|`RKN_TRUSTED_PROXY`|N/A|`False`|Indicate if Rekono is running with a trusted reverse proxy|
|`RKN_ALLOWED_HOSTS`|`security.allowed-hosts`|[`localhost`, `127.0.0.1`, `::1`]|Hosts allowed to access Rekono|
|`RKN_SECRET_KEY`|`security.secret-key`|Generated randomly|Security key used to sign JWT tokens|