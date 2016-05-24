# Services in the Translation Tool

Documentation: http://symfony.com/doc/current/book/service_container.html

### Define via a configuration file
Path to service configuration:
[`/src/org/dokuwiki/translatorBundle/Resources/config/services.yml`](https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Resources/config/services.yml)

(parameters in the configuration have to be defined in [`/app/config/parameters.yml`](https://github.com/dokufreaks/dokuwiki-translation/blob/master/app/config/parameters.yml.dist))

### Usage
Service can be obtained from the service container ([docs](http://symfony.com/doc/current/book/service_container.html)) by using the id of the service. (All the available services can be seen in the generated cache file `app/cache/dev/appDevDebugProjectContainer.php`)

- for commands: available when extending ContainerAwareCommand
```php
class UpdateCommand extends ContainerAwareCommand {
    ...
    $yourservice = $this->getContainer()->get('your_service_by_id');
    $repositoryManager = $this->getContainer()->get('repository_manager');
    ...
}
```
- for controllers: A Controller contains a container, reachable via shortcut `get()`
```php
class PluginController extends Controller {
    ...
    $yourservice = $this->get('your_service_by_id');
    $validatorFactory = $this->get('user_translation_validator_factory');
    ...
}
```
- for services: Add another service as argument (which are defined in the service configuration file)
```yml
 your_service:
        class: org\dokuwiki\translatorBundle\Services\YourService
        arguments: [@your_other_service_by_id]
 mail_service:
        class: org\dokuwiki\translatorBundle\Services\Mail\MailService
        arguments: [@mailer, @twig, "%mailer_from%", @logger]
```

### Additional Services Defined for Translation Tool
Per service id a short explanation:

 *  **repository_manager**: RepositoryManager object

    Manages `Repository` objects. 
    (`Repository` is git repository where the language files are read and against which the patch are created and send)

 *  **repository_stats**: RepositoryStats object

    Clears and updates `LanguageStatsEntity` objects, which hold the completion per language. (stored in languageStats table in database)

 * **doku_wiki_repository_api**: DokuWikiRepositoryAPI object

    Retrieves extension info from the 'pluginrepo' plugin at dokuwiki.org (and caches it locally) and updates the RepositoryEntity objects. 


 * **plugin_name_validator**: PluginNameValidator object

    Validates plugin name. Used by the PluginName constraint via alias 'dwplugin'. This constraint is applied in `/src/org/dokuwiki/translatorBundle/Resources/config/validation.yml`
        
 * **language_manager**: LanguageManager object

    Parse language files as found in a repository. Find language of visitor.

 * **git_service**: GitService
 
    Open/clone repositories, giving GitRepository objects. Access to the git binary 

 * **mail_service**: MailService
    
    Mailer with Twig template support

 * **git_hub_service**: GitHubService

    Access to Github api

 * **git_hub_status_service**: GitHubStatusService
    
    Check availability of Github

 * **user_translation_validator_factory**: UserTranslationValidatorFactory
    
    Provides a UserTranslationValidator used for checking submitted translations

 * **translation_preparer**: TranslationPreparer
    
    Prepare the data for the translation form

 * **doku_wiki_toolbar_extension**: DokuWikiToolbarExtension
    
    Extension of Twig: registers a simple function dokuWikiToolbar() that includes a template file. Usage: `{{ dokuWikiToolbar() }}`

 * **highlight_whitespace**: HighlightWhitespaceExtension

    Extension of Twig: mark whitespaces with colors to notice translators. Usage: `{{ your.text|highlight_whitespace }}`
    
 * **listener.before_controller**:
   ?
       
 * **listener.kernel_exception**:
   ?

        