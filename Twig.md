# Installation
`composer require twig/twig`

# Configuration

1. Create a twig.yml file in the app/config/services directory
2. Add Below definitions to it:
```yml
services:
    twig.loader:
        class: Twig_Loader_Filesystem
        arguments:
          - '%kernel.root_dir%/../src/FrontEndBundle/Resources/views'

    twig:
        class: Twig_Environment
        arguments:
          - "@twig.loader"
          - cache: "%kernel.cache_dir%/twig"
        calls:
          - [addGlobal, ['env', "%kernel.environment%"]]
```
**I have multiple directories for my views**  
Twig_Loader_Filesystem accepts an array of paths so you can easily add them as you need:
```yml
twig.loader:
        class: Twig_Loader_Filesystem
        arguments:
          - '%kernel.root_dir%/../src/FrontEndBundle/Resources/views'
          - '%kernel.root_dir%/../src/AwesomeBundle/Resources/views'
```
**I want global variables**  
It's as simple as adding method calls: addGlobal('key', 'value'): 
```yml
twig:
        #...
        calls:
          - [addGlobal, ['env', "%kernel.environment%"]]
          - [addGlobal, ['my-global-variable', "I am global"]]
```

For further configuration possibilities visit the [Twig project page](http://twig.sensiolabs.org/documentation) and the [Symfony service container documentation](http://symfony.com/doc/current/service_container.html)

That's it.