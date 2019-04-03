## Configure PhpStorm for unit testing

[Ressource](https://stackoverflow.com/questions/47569173/how-to-configure-phpstorm-to-use-symfony-phpunit-bridge)

```bash
composer require --dev symfony/test-pack
bin/phpunit
```

In the phpstorm parameters, look for `test`, then in `FrameworkTest`, add a new configuration for the current project. \
Select `Path to phpunit` with the path `/your_app/vendor/symfony/phpunit-bridge/bin/simple-phpunit` \
Select `Default configuration file` with the path `/your_app/phpunit.xml.dist`

### Usage

```bash
bin/phpunit
```

Or, in Phpstorm `run => run test`

## Configure PhpStorm to use PhpCodesniffer with the symfony standard

[Ressource](https://numediaweb.com/php-code-beautifier-phpstorm/1616)

Install PhpCodesniffer globally, it will be installed in `~/.config/composer`

```bash
composer global require "squizlabs/php_codesniffer=*"
```

Install the symfony coding standard locally

```bash
composer require --dev escapestudios/symfony2-coding-standard:3.x-dev
```
In PhpStorm, under `Tools => ExternalTools` add a new external tool with those specific parameters \
Name: `phpcbf single file` \
Description: `Fix PHP Codesniffer warnings using PHP Code Beautifier and Fixer` \
Dans phpstorm `settings => tools => external tool => +` \
Program: `/home/luc/.config/composer/vendor/bin/phpcbf` \
Arguments: `--report=full --standard=Symfony $FileDir$/$FileName$` \
Working directory: `$ProjectFileDir$`

### Usage

In PhpStorm, in a php file, right clic `external tool => phpcbf single file` \ 
You are free to add a new keymap for this action.