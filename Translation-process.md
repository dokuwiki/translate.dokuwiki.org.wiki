The translation process is divided with the following steps:

1. An author add plugin to the tool (`/plugin`) (repository state: waiting) - See [[Add New Plugin Form|Forms#add-new-plugin-form]]
2.   a. The author confirms the activation mail (`/plugin/{name}/activate/{key}`) (repository state: initialProcessing)

    b. *alternative*: server admin adds plugin directly using `dokuwiki:add` command (repository state: initialProcessing)
3. Get the extension from a Git repository
4. Process the translation files to a local format
5. User creates a new translation (`/translate/plugin/<name>`) - See [[Translation Form|Forms#translation-form]]
    
    Results in TranslationUpdateEntity added with an id and state 'undone' and the translation stored in `[datafolder]/<type>/<name>/updates/<id>.update`
6.  A 5 min cronjob will pick up the pending updates. In that process the translation is transformed to language file and send to the extension author.

Regulary [[Cronjobs|CronJob Overview]]:
* Every 5 min:

    For repositories(>agetoupdate,max updateperrun and \<max errors ) perform: Repository->update() 
    * basepath: `[datafolder]/<type>/<name>` e.g. `[datafolder]/plugin/indexmenu` 
    * create dir if not existing, set lock
    * update from remote: 
       * if repository exists, pull changes and push to fork, else:   
       * create remote fork (if github) in the account https://github.com/dokuwiki-translate
       * create local clone in `[datafolder]/<type>/<name>/repository`
       * if fork or clone fails, delete whole `[datafolder]/<type>/<name>/` folder
    * if success: 
       * reset error count and last update time
       * if 'initialProcessing' it set repository state to 'active' and sent extension ready mail
    * if failed:
       * set error and sent error mail
    
    For all TranslationUpdateEntities with state 'undone' perform:
    * get its Repository
    * create patch and sent it
       * make folder `[datafolder]/<type>/<name>/tmp`
       * create local clone in `[datafolder]/<type>/<name>/tmp`
       * get array with LocalText objects from `[datafolder]/<type>/<name>/updates/<id>.update`
       * add for each LocalText a language file to local git 
       * commit the additions to local git
       * remoteadd 'github', branch 'lang_update_<id>', checkout, push to 'github'
       * create pull request
    * if failed:
       * set error and set error mail
    * remove temporary folder
    
    Finalize by sending all the mail in the spool.
    

* At start of every day:
     
     Update info from pluginrepo

