Commit: https://github.com/indianracingcommunity/RLIProject/commit/64377c63a060d5be5e2308252618713b9cc86403 introduced database backups to Google Drive.

Full list of changes made in the commit are listed here: https://github.com/indianracingcommunity/RLIProject/issues/200#issuecomment-1701852920

## Features
* Ability to create a zipped local database dump. <br>
For the Dev environment, this is achieved by running the following command in the `irc-app` shell. <br>
`php artisan db:dump` <br>
> The database dump is saved in `storage/backups/`

* DB Backups to Google Drive are setup to run at 6a.m. daily. This is set in the [app/Console/Kernel.php](https://github.com/indianracingcommunity/RLIProject/commit/64377c63a060d5be5e2308252618713b9cc86403#diff-3e91b9df26f6ed49ead694c97ddcddf5f3c3e878390064d0b8849f22d54e5603) file. <br>
Backups can be manually run by running the following command in the `irc-app` shell. <br>
`php artisan db:backup`

For the setup of the google drive backup folder, a service account was created for API access to IRC's google account resources.
A folder was created, by API, in the service account. Post which, permissions to write were shared to the IRC email account. The folder, with all backups, for each environment, is present under the root directory, which is present in the 'Shared with me' section when viewing it from Google Drive.

## Setup
For this setup to work, the following changes are required to be made in the `.env` file.
```
# Indicates that google driver is the filesystem for cloud
FILESYSTEM_CLOUD=google

# Full file path of the service account credential. Received when creating the service account.
GOOGLE_CLIENT_SECRET="${PROJECT_DIR}/service-account-credentials.json"

# Folder shared to the email ID, created by API in the service account
GOOGLE_DRIVE_ROOT_FOLDER=rliproject_datastore

# Google drive backup folder, within the above root folder.
GOOGLE_DRIVE_DB_BACKUPS_FOLDER="${APP_ENV}/db_backups" 
```

### References
* [Google PHP API Client](https://github.com/googleapis/google-api-php-client)
* [Service Account connection](https://laracasts.com/discuss/channels/tips/google-api-service-account-connection-laravel-5)
* [Flysystem adapter for Google Drive](https://github.com/masbug/flysystem-google-drive-ext/tree/1.x)
* [Guide for setting up the API](https://quantizd.com/google-drive-client-api-with-laravel/)
* [Another guide](https://gist.github.com/sergomet/f234cc7a8351352170eb547cccd65011)
* [Google Drive operations on PHP (Examples)](https://github.com/ivanvermeyen/laravel-google-drive-demo/blob/master/routes/web.php#L1)
* [Starting the scheduler](https://laravel.com/docs/6.x/scheduling#introduction)