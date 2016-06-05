## Add new plugin Form
`routing.yml` points for adding new plugin at `/plugin` to:

[PluginController][1]::indexAction(Request $request) which
 - creates empty [RepositoryEntity][5] object
 - creates form with [org\dokuwiki\translatorBundle\Form\RepositoryCreateType][2] class
 - handle, validate and display the form

Twig template: [/translatorBundle/Resources/views/Plugin/add.html.twig][3]

Validating the form means validating the entity connected to the form. 
Validation asserts for RepositoryEntity are listed in [`validation.yml`][4].

Uses a custom validator for checking existance of pluginnames: [PluginName][6] and [PluginNameValidator][7]

If success, the RepositoryEntity is stored with state STATE_WAITING_FOR_APPROVAL, and an activation key is sent to the email provided in the form.


[1]: https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Controller/PluginController.php
[2]: https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Form/RepositoryCreateType.php
[3]: https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Resources/views/Plugin/add.html.twig
[4]: https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Resources/config/validation.yml
[5]: https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Entity/RepositoryEntity.php
[6]: https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Validator/PluginName.php
[7]: https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Validator/PluginNameValidator.php

## Translation form