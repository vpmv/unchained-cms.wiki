Unchained is built upon Symfony 4.2 components, using a custom kernel. 

# Requirements
* PHP 7.4
* Composer [Get composer](https://getcomposer.org)
* Yarn [Get Yarn](https://yarnpkg.com/lang/en/docs/install)
* A webserver (Apache/Nginx)
* A MySQL database (other platforms may follow)

# Installation
As of Symfony 4.2, dotenv files (`.env`) are overloaded by the bootstrapper. The default environment file is a template for the application. To override any values, you have to create `.env.local`

* Install using `git clone <this-repo>` and running `composer install`. 
* Now copy `.env` to `.env.local` and configure your database and the default locale. 
* Enable the default administrator by copying the dist file: `$ cd /user/config/framework && cp security.yaml.dist security.yaml`
* Run `yarn install` followed by `yarn encore prod` to build the frontend. 
* Depending on your setup, you may need to copy the contents of /public/build somewhere else

The database tables for your applications are automatically generated durinng runtime. All you need to do is configure translations within `/user/translations/messages.en.yaml` (default locale can be edited in `.env.local`) <br>
[More on translations](translations)

# Usage with docker
You can easily setup a Docker container using this project. You have to govern this yourself. I suggest using [php:7.4.8-apache-buster](https://hub.docker.com/_/php). A .htaccess file is already in place. There might be a dedicated Unchained Docker image available some day.