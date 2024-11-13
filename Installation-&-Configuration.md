Welcome to the product-api wiki!


##  Requirements
PHP version at least 8.2
MySQL >= 5.7 or MariaDB >= 10.2
[Composer](https://getcomposer.org/) >= v2.2.0


##  Cloning the repository
Clone the mainbranch of the Applocation GitHub repository into a folder.

`
git clone https://github.com/kemalyen/product-api.git --branch main --single-branch
`


##  Running the composer
Change dir into the application folder and run:

`
composer install --no-dev
`

##  Setup database
Copy the .env.example file to .env and update the environment file according to your settings

Create the database structure using artisan migrate command:

`
php artisan migrate
`

The app is coming with a sample data so highly advised to run the dataseeder to generate the sample data. 

`
PHP artisan db:seed
`

You may always remove the sample data after learning the application. 

##  Configuration
Give read/write access to the storage and bootstrap/cache directories.


