# Services in the Translation Tool

Documentation: http://symfony.com/doc/current/book/service_container.html

Path to service configuration:
`/src/org/dokuwiki/translatorBundle/Resources/config/services.yml`

(parameters in the configuration are defined in `/app/config/parameters.yml`)

Per service key name a short explanation:

 *  **repository_manager**: RepositoryManager object

    Manages `Repository` objects. 
    (`Repository` is git repository where the language files are read and against which the patch are created and send)

 *  **repository_stats**: RepositoryStats object

    Clears and updates `LanguageStatsEntity` objects, which hold the completion per language. (stored in languageStats table in database)

 * **doku_wiki_repository_api**: DokuWikiRepositoryAPI object

    Retrieves extension info from the 'pluginrepo' plugin at dokuwiki.org (and caches it locally) and updates the RepositoryEntity objects. 


 * **plugin_name_validator**: PluginNameValidator object
        class: "%plugin_name_validator.class%"
        tags:
            - { name: validator.constraint_validator, alias: dwplugin }
        calls:
            - [setApi, [@doku_wiki_repository_api]]

 * **language_manager**:
        class: "%language_manager.class%"



 * **git_service**:
        class: org\dokuwiki\translatorBundle\Services\Git\GitService
        arguments: ["%git_bin%", "%command_timeout%"]

 * **mail_service**:
        class: org\dokuwiki\translatorBundle\Services\Mail\MailService
        arguments: [@mailer, @twig, "%mailer_from%", @logger]

 * **git_hub_service**:
        class: org\dokuwiki\translatorBundle\Services\GitHub\GitHubService
        arguments: ["%git_hub_token%", "%data%", "%git_hub_url%"]

 * **git_hub_status_service**:
        class: org\dokuwiki\translatorBundle\Services\GitHub\GitHubStatusService
        arguments: []

 * **user_translation_validator_factory**:
        class: org\dokuwiki\translatorBundle\Services\Language\UserTranslationValidatorFactory
        arguments: [@validator]

 * **translation_preparer**:
        class: org\dokuwiki\translatorBundle\Services\Language\TranslationPreparer
        arguments: [@validator]

 * **doku_wiki_toolbar_extension**:
        class: org\dokuwiki\translatorBundle\Twig\DokuWikiToolbarExtension
        tags:
            - { name: twig.extension }

 * **highlight_whitespace**:

 * **listener.before_controller**:
   ?
       
 * **listener.kernel_exception**:
   ?

        