## What is the configuration of the server setup?
- [Docker compose](https://github.com/indianracingcommunity/RLIProject/blob/dev4.0/docker-compose.yml) is used to configure the website docker services.
- [PHP-FPM](https://hub.docker.com/_/php) serves as the application container.
- The app(Laravel) running on the service requires permissions to the [storage](https://github.com/indianracingcommunity/RLIProject/tree/master/storage) folder to persist session data and write/append application logs.
- The RLIProject repo is mounted as a volume on the PHP-FPM container.

## What is the state of the folder and its contents when the container is live?
- storage and all its children are owned by `root:root` within the container.
- PHP-FPM service is currently configured with the default user:group `www-data:www-data`.
- The permission is denied to write and append exists only on Linux.

## Why does this permission issue exist only on Linux?
- As mentioned [here by VSCode](https://code.visualstudio.com/remote/advancedcontainers/add-nonroot-user), for Linux:
> Inside the container, any mounted files/folders will have the exact same permissions as outside the container - including the owner user ID (UID) and group ID (GID). Because of this, your container user will either need to have the same UID or be in a group with the same GID.
- Hence, root user mentioned in the container corresponds to the logged in user of the host. In production, that would be `ubuntu`.
- Meanwhile on Mac and Windows, local user is permitted to perform all file operations.

## What are the options available to solve the issue?
1. [Change the permissions of the storage folder](https://stackoverflow.com/questions/48619445/permission-denied-error-using-laravel-docker) and its children to be owned by `www-data:www-data`.
1. [Change the root user](https://stackoverflow.com/questions/68872388/laravel-and-docker-permission-issue-cant-save-files) of the service in the Dockerfile for PHP-FPM to be www-data.
1. [Add www-data to the root group](https://medium.com/@diegohquintale/solve-permission-denied-error-while-using-a-dockerized-php-environment-7790df72fc62).
1. [Change the user](https://github.com/aschmelyun/docker-compose-laravel/blob/main/dockerfiles/php.dockerfile) within the PHP-FPM configuration to be root.

## What solved the issue?
- Configuring the user:group to `root:root` resolved the issue. Refer to [this commit](https://github.com/indianracingcommunity/RLIProject/commit/fc33e36bf652471886a8ac554573b4c48aace875).
- However, according to a [forum on Linode](https://www.linode.com/community/questions/11572/should-php-run-as-www-data-or-as-the-user-who-owns-the-website), this poses potential security risks. We will look for more secure alternatives in the future.

### References
- [OS wise Filesystem Docker mount permissions](https://code.visualstudio.com/remote/advancedcontainers/add-nonroot-user)
- [PHP user permissions - Thread with security concerns](https://www.linode.com/community/questions/11572/should-php-run-as-www-data-or-as-the-user-who-owns-the-website)
- [Permissions in numeric code](https://www.pluralsight.com/blog/it-ops/linux-file-permissions)
- [System user for composer and artisan commands, chmod & chown reference](https://stackoverflow.com/questions/48619445/permission-denied-error-using-laravel-docker)
- [System user for composer and artisan commands DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-and-set-up-laravel-with-docker-compose-on-ubuntu-22-04)
- [docker-compose 1000:1000](https://stackoverflow.com/questions/68872388/laravel-and-docker-permission-issue-cant-save-files)
- [php-fpm reference Dockerfile](https://github.com/docker-library/php/blob/57b41cfc2d1e07acab2e60d59a0cb19d83056fc1/7.0/jessie/fpm/Dockerfile)
- [addgroup & adduser laravel](https://medium.com/@diegohquintale/solve-permission-denied-error-while-using-a-dockerized-php-environment-7790df72fc62)
- [sed replace user laravel](https://github.com/aschmelyun/docker-compose-laravel/blob/main/dockerfiles/php.dockerfile)
- [Docker compose env/args for uid & gid](https://aschmelyun.com/blog/fixing-permissions-issues-with-docker-compose-and-php/)