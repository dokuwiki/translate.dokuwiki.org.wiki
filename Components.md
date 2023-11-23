

Configuration used by composer to install the specified dependencies:
https://github.com/dokufreaks/dokuwiki-translation/blob/master/composer.json


* Router: http://symfony.com/doc/current/book/routing.html (router, url generation)
* Doctrine: Object-relational mapping from PHP to database, see http://symfony.com/doc/current/book/doctrine.html
* Twig: Templating language, see http://symfony.com/doc/current/book/templating.html
* Assetic: Can serve  files such as CSS, JavaScript and image files, and do combining, compiling and optimizing before serving them.  http://symfony.com/doc/current/cookbook/assetic/index.html http://symfony.com/doc/current/cookbook/assetic/asset_management.html
* Validation: http://symfony.com/doc/current/book/validation.html
* Forms: http://symfony.com/doc/current/book/forms.html
* Services: http://symfony.com/doc/current/book/service_container.html

## Symfony Standard Edition (start of tool)

The code of the tool is started with stuff from the Symfony Standard Edition. Now lot of updates are performed, so the list below could be really outdated...., but the list provided useful pointers to docs at least.

---copy-paste---

The Symfony Standard Edition is configured with the following defaults:
  * Twig is the only configured template engine;
  * Doctrine ORM/DBAL is configured;
  * Swiftmailer is configured;
  * Annotations for everything are enabled.

It comes pre-configured with the following bundles:

  * **FrameworkBundle** - The core Symfony framework bundle
  * [**SensioFrameworkExtraBundle**][6] - Adds several enhancements, including
    template and routing annotation capability
  * [**DoctrineBundle**][7] - Adds support for the Doctrine ORM
  * [**TwigBundle**][8] - Adds support for the Twig templating engine
  * [**SecurityBundle**][9] - Adds security by integrating Symfony's security
    component
  * [**SwiftmailerBundle**][10] - Adds support for Swiftmailer, a library for
    sending emails
  * [**MonologBundle**][11] - Adds support for Monolog, a logging library
  * [**AsseticBundle**][12] - Adds support for Assetic, an asset processing
    library
  * [**JMSSecurityExtraBundle**][13] - Allows security to be added via
    annotations
  * [**JMSDiExtraBundle**][14] - Adds more powerful dependency injection
    features
  * **WebProfilerBundle** (in dev/test env) - Adds profiling functionality and
    the web debug toolbar
  * **SensioDistributionBundle** (in dev/test env) - Adds functionality for
    configuring and working with Symfony distributions
  * [**SensioGeneratorBundle**][15] (in dev/test env) - Adds code generation
    capabilities
  * **AcmeDemoBundle** (in dev/test env) - A demo bundle with some example
    code

Enjoy!

[1]:  http://symfony.com/doc/2.1/book/installation.html
[2]:  http://getcomposer.org/
[3]:  http://symfony.com/download
[4]:  http://symfony.com/doc/2.1/quick_tour/the_big_picture.html
[5]:  http://symfony.com/doc/2.1/index.html
[6]:  http://symfony.com/doc/2.1/bundles/SensioFrameworkExtraBundle/index.html
[7]:  http://symfony.com/doc/2.1/book/doctrine.html
[8]:  http://symfony.com/doc/2.1/book/templating.html
[9]:  http://symfony.com/doc/2.1/book/security.html
[10]: http://symfony.com/doc/2.1/cookbook/email.html
[11]: http://symfony.com/doc/2.1/cookbook/logging/monolog.html
[12]: http://symfony.com/doc/2.1/cookbook/assetic/asset_management.html
[13]: http://jmsyst.com/bundles/JMSSecurityExtraBundle/master
[14]: http://jmsyst.com/bundles/JMSDiExtraBundle/master
[15]: http://symfony.com/doc/2.1/bundles/SensioGeneratorBundle/index.html