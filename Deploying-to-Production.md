The `master` branch is automatically deployed to the DokuWiki server.

Details can be seen in the [deploy action](https://github.com/dokuwiki/translate.dokuwiki.org/blob/master/.github/workflows/deploy.yaml).

Basically it will:

  * create a `.env.local` file with the appropriate secrets for running on production
  * install the composer dependencies (without dev dependencies)
  * build the JavaScript and CSS (removing dev dependencies afterwards)
  * create a backup of the database on the server
  * rsync the results to the server
  * run database migrations and housekeeping on the server

All secrets are defined as repository secrets at Github.