[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

# Welcome to the Lavalite cms wiki.

## System Requirements

Lavalite is designed to run on a  machine with PHP 5.5 and MySQL 5.5.

* PHP >= 5.5.9 with
    * OpenSSL PHP Extension
    * PDO PHP Extension
    * Mbstring PHP Extension
    * Tokenizer PHP Extension
* [Composer](https://getcomposer.org) installed to load the dependencies of Lavalite.

## Installation

It is really easy to install the CMS in 4 steps.

1. You may install by cloning from github, or via composer.
  * Github:
    * `git clone git@github.com:LavaLite/cms.git`
    * From a command line open in the folder, run `composer install`.
  * Composer:
    * `composer create-project LavaLite/cms --prefer-dist website`
2. Enter your database details in `.env` file on root folder.
3. Run `php artisan migrate --seed` to setup your database.
4. You can configure the site in the config folder before production.

####Permissions
Lavalite may require one set of permissions to be configured: folders within `storage` require write access by the web server.
For more detals on installation check laravel installation giude
http://laravel.com/docs/5.1/installation