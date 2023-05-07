## Docker commands fail or deafult credentials don't work for me

It has been tested that the Docker installation fails with versions like `1.29.2`. Upgrade your `docker-compose` version to a recent one because the Rekono `docker-compose.yml` use modern syntax that needs it.



## How can I change the port where Rekono is running on?

In Docker environments, the Rekono ports can be easily changed in the [docker-compose.yml](https://github.com/pablosnt/rekono/blob/main/docker-compose.yml) file:

```yaml
nginx:
    restart: always
    build:
      context: .
      dockerfile: docker/nginx/Dockerfile
    image: rekono-nginx:latest
    hostname: nginx
    container_name: nginx
    ports:
      - <custom http port>:80
      - <custom https port>:443
```

In this way, exposed Nginx ports are mapped to specific custom local ports.



## How can I deploy Rekono under specific web path?

The web path where Rekono is deployed should be managed using a reverse proxy like Nginx. In Docker environments the [nginx.conf](https://github.com/pablosnt/rekono/blob/main/docker/nginx/nginx.conf) file can be customized for that.

Moreover, the frontend must be configured to use the correct backend endpoints. For that, the `.env` file in the [frontend root directory](https://github.com/pablosnt/rekono/tree/main/rekono/frontend) (see [Configuration](https://github.com/pablosnt/rekono/wiki/Configuration#frontend)) should be configured:

```
VUE_APP_ROOT_BACKEND_PATH=/<my web root path>
```

Finally, it's needed to configure the backend with the environment variable `RKN_ROOT_PATH` or the `rootpath` property (see [Configuration](https://github.com/pablosnt/rekono/wiki/Configuration#backend)), to apply the custom web path in the API REST documentation.