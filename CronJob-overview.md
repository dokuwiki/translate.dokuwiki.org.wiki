Some tasks in the translation tool need to be executed regularly. This is done by using cronjobs calling [[commands]].

Jobs are set up for the `translate` user in their personal crontab. They can be edited by calling `crontab -e` as the user.

```
10  0 * * * php /var/www/translate/application/bin/console dokuwiki:updateDwApi
*/5 * * * * php /var/www/translate/application/bin/console dokuwiki:updateGit
```

Timing:
 * `10  0 * * *`  runs 10 minutes after midnight
 * `*/5 * * * *`  runs every 5 minutes