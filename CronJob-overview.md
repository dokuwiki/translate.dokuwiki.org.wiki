The translation tool has also a set of commands to perform some tasks. Two commands are triggered by using a cronjob.

See [[Commands]] for the details about the commands.

The translation tool runs two cron jobs, the other commands are for manual administration tasks.

```
10  0 * * * php /var/www/translate/htdocs/app/console dokuwiki:updateDwApi --env=prod
*/5 * * * * php /var/www/translate/htdocs/app/console dokuwiki:updateGit --env=prod
```
Timing:
 * `10  0 * * *`  runs at 0:10 (midnight) 
 * `*/5 * * * *`  runs every 5 minutes)