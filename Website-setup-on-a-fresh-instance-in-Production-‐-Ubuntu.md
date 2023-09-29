1. Clone the repository: `git clone https://github.com/indianracingcommunity/RLIProject.git`
1. Copy .env from a trusted source (or Create) meant for Prod to the root of the repository: `scp -i <ssh_private_key>.pem <local_user>/RLIProject/.env <prod_user>@<prod_host>:~/RLIProject/`
1. Copy the Google service account credentials to the root of the repository, to be named `service-account-credentials.json`.
1. Copy / (Download & Unzip) the production database (.sql) in `build/prod/db`.
1. Copy asset files, such as timetrials data, from the previous prod instance, to `storage/app/public`.
1. Run the setup script [**DO NOT RUN AS ROOT**], (*Assuming you are in the root directory of the project*): `./build/prod/first_time_setup_ubuntu.sh`
1. Run `newgrp docker`

Note: Shell script changes in build/prod may be required for different OS