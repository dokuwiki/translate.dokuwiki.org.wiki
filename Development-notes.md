## handy console commands

print current config of services from a bundle with that key

    php bin/console debug:config twig

dump tree with example config, including what is possible

    php bin/console config:dump twig
    php bin/console config:dump framework cache

autowiring is autowirable part of the services in container

    php bin/console debug:autowiring
    php bin/console debug:container

Dependency injection: Autowire works for arguments of constructor of services (anything in src/) and the methods in the controllers 

Parameters in container

    php bin/console debug:container --parameters

Usage:
```yaml
services:
    App\Service\ServiceObject:
        arguments:
            $argumentName: '%app.contents_dir%'
```
or
```
public function __construct(
        private HttpClientInterface $httpClient,
        private CacheInterface $cache,
        #[Autowire('%app.contents_dir%')]
        private bool $isDebug
    ) {}
```
or in a controller: `$this->getParameter('app.contents_dir');`

Parse environment variables

    php bin/console debug:dotenv


    