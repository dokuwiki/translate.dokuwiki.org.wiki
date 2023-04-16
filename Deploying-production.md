
Pull from repository

Migrate database.
 - `bin/console doctrine:migrations:migrate` This command executes all migration files that have not already been run against your database. You should run this command on production when you deploy to keep your production database up-to-date.

If going in production, also `App_KernelProdContainer.preload.php` can be generated. Which can be referred from php 7.4 for preloading by setting `config/preload.php` for the `opcache.preload` setting in `php.ini`.

- `php bin/console cache:clear --env=prod` among other things, it will also generate the preload file.

see also https://symfonycasts.com/screencast/symfony6-upgrade/framework-bundle-recipe#the-new-preload-php-file

