# Installation
`composer require symfony/monolog-bundle`

# Configuration

1. Create a logger.yml file in the app/config/services directory
2. Add Below definitions to it:
```yml
monolog:
    handlers:
        main:
            type:  stream
            path:  "%kernel.logs_dir%/%kernel.environment%.log"
            level: debug
```
3. Usage
```php $logger->info('hello world'); ```

For further configuration possibilities visit the [Symfony Monolog page](http://symfony.com/doc/current/logging.html) and the [Monolog project](https://github.com/Seldaek/monolog)

That's it.