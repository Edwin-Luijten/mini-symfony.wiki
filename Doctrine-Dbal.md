# Installation
`composer require doctrine/dbal`

# Configuration

1. Create a dbal.yml file in the app/config/services directory
2. Add Below definitions to it (you can move the `Connection settings` parameters to the parameters.yml file):
```yml
parameters:
  # Connection settings
  database_driver: pdo_mysql
  database_host: ~
  database_port: 3306
  database_name: ~
  database_user: ~
  database_password: ~

  # Connection Array to pass along as argument for the dbal service
  database:
    driver:   "%database_driver%"
    host:     "%database_host%"
    port:     "%database_port%"
    dbname:   "%database_name%"
    user:     "%database_user%"
    password: "%database_password%"
    charset:  UTF8
    server_version: 5.6

services:
  dbal_config:
    class: Doctrine\DBAL\Configuration

  dbal:
    class: Doctrine\DBAL\Connection
    factory: ['Doctrine\DBAL\DriverManager', getConnection]
    arguments:
      - '%database%'
      - '@dbal_config'
```

For further configuration possibilities visit the [Dbal project page](http://docs.doctrine-project.org/projects/doctrine-dbal/en/latest/index.html) and the [Symfony service container documentation](http://symfony.com/doc/current/service_container.html)

That's it.