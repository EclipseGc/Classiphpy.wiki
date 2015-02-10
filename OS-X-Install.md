After you have done your git clone and changed into the cloned directory...
This uses composer.

On my Mac (Yosemite) I ran
# composer.phar install
Loading composer repositories with package information
Installing dependencies (including require-dev)
  - Installing phpdocumentor/reflection-docblock (2.0.4)
    Downloading: 100%         

  - Installing grom358/pharborist (dev-master d43797f)
    Cloning d43797fffbf0065a568a5964a3729e678664624b

  - Installing sebastian/version (1.0.4)
    Downloading: 100%         

  - Installing sebastian/global-state (1.0.0)
    Downloading: 100%         

  - Installing sebastian/recursion-context (1.0.0)
    Downloading: 100%         

  - Installing sebastian/exporter (1.2.0)
    Downloading: 100%         

  - Installing sebastian/environment (1.2.1)
    Downloading: 100%         

  - Installing sebastian/diff (1.2.0)
    Downloading: 100%         

  - Installing sebastian/comparator (1.1.1)
    Downloading: 100%         

  - Installing symfony/yaml (v2.6.4)
    Downloading: 100%         

  - Installing doctrine/instantiator (1.0.4)
    Downloading: 100%         

  - Installing phpspec/prophecy (v1.3.1)
    Downloading: 100%         

  - Installing phpunit/php-text-template (1.2.0)
    Downloading: 100%         

  - Installing phpunit/phpunit-mock-objects (2.3.0)
    Downloading: 100%         

  - Installing phpunit/php-timer (1.0.5)
    Downloading: 100%         

  - Installing phpunit/php-file-iterator (1.3.4)
    Downloading: 100%         

  - Installing phpunit/php-token-stream (1.4.0)
    Downloading: 100%         

  - Installing phpunit/php-code-coverage (2.0.15)
    Downloading: 100%         

  - Installing phpunit/phpunit (4.5.0)
    Downloading: 100%         

phpdocumentor/reflection-docblock suggests installing dflydev/markdown (~1.0)  
phpdocumentor/reflection-docblock suggests installing erusev/parsedown (~1.0)  
sebastian/global-state suggests installing ext-uopz (*)  
phpunit/php-code-coverage suggests installing ext-xdebug (>=2.2.1)  
phpunit/phpunit suggests installing phpunit/php-invoker (~1.1)  
Writing lock file  
Generating autoload files  

--  
Not sure what the last 5 lines about "suggests installing..." means... yet!  
Apparently, all the files got installed in a folder below the 'git clone' destination named 'vendor'.  
