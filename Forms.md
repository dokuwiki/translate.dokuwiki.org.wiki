## Add New Plugin Form
`routing.yml` points for adding new plugin at `/plugin` to:

[PluginController][1]->indexAction(Request $request) which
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

## Translation Form

`routing.yml` points for translating DokuWiki core at `/translate/dokuwiki` and plugins at `/translate/plugin/<name>` to:

[TranslationController][10]->translateCoreAction() and respectively ->translatePluginAction() which calls TranslationController->translate() for
 - prepare language
 - get name and email from cookie if available
 - captcha
 - display the form

Twig template: [/translatorBundle/Resources/views/Translate/translate.html.twig][11]

Saving the content of the form is performed with url `/translate/save` by TranslationController->saveAction() which
 - get a [Repository][15]
 - check sent data
 - validate translation by using [UserTranslationValidatorFactory][12] (a [[service|Services]]), which uses the [UserTranslationValidator][13]
 - if errors call again TranslationController->translate()
 - store translation change as [TranslationUpdateEntity][14] and `[datafolder]/updates/<id>.update` with Repository->addTranslationUpdate()
 - forward to thanks page

[10]: https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Controller/TranslationController.php
[11]: https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Resources/views/Translate/translate.html.twig
[12]: https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Services/Language/UserTranslationValidatorFactory.php
[13]: https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Services/Language/UserTranslationValidator.php
[14]: https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Entity/TranslationUpdateEntity.php
[15]: https://github.com/dokufreaks/dokuwiki-translation/blob/master/src/org/dokuwiki/translatorBundle/Services/Repository/Repository.php