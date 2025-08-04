Unchained is built upon Symfony 7.3 components, using a custom kernel.

## Docker
Installation is easiest using [Docker](https://docs.docker.com). The project comes with a Dockerfile and production ready Compose configurations.

Please adjust these to your liking, using the project as build context. The official image isn't actively maintained. 

### Prerequisites

The application relies on the existence of basic configuration files within the default `/user` directory. It'll attempt to create them when omitted:

* `/user/config.yaml` for global configuration
* `/user/applications.yaml` for application registration
* `/user/config/framework/security.yaml` for the user login
* `/user/assets/user.js` as the front-end build entrypoint

If any of the above files do not exist, the container will attempt to use the `*.dist` default.

Not sure where to start next? You can add the environment variable `INCLUDE_EXAMPLES="true"` to let the container generate the default applications.

## Bare metal

### Requirements

* PHP 8.4
* MySQL / MariaDB
* NodeJS ([NodeSource](https://github.com/nodesource/distributions/blob/master/DEV_README.md) _or_ [NVM](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating)) + [Yarn](https://yarnpkg.com/lang/en/docs/install/)
* [Composer](https://getcomposer.org/download)

### Installation

* Clone this repository:<br>
```
git clone git@github.com:vpmv/unchained-cms.git
```
* Install vendor packages:
```
php composer.phar install
```
* Copy `.env` to `.env.local` and configure your environment & database connection.
* Enable the default administrator by copying `/user/config/framework/security.yaml.dist` to `[..]/framework/security.yaml`
* Install and build front-end:
```
yarn install
yarn encore prod
```
It's recommended to install the sources outside your public mount point (e.g. public_html). When `public/index.php` is nested further, please edit this first line (`require_once __DIR__ .'/../config/bootstrap.php'`) by pointing to the installation directory, e.g. `__DIR__.'/../../unchained/config/bootstrap.php`.


## Post-install

Please refer to [Creating Applications](applications) to set the stage for your application.

The database tables for your applications are automatically generated during runtime. All you need to do is configure translations within `/user/translations/messages.en.yaml` (default locale can be edited in `.env.local`) <br>
[More on translations](translations)


### Extending the front-end

The front-end is compiled with Symfony's Webpack Encore, and the packages are managed by Yarn. 

You can extend on the example entrypoint in `/user/assets/user.js`. When ready execute:

```shell
docker exec <container> yarn encore prod 
```

Or, when using Docker Compose:
```shell
docker compose exec php yarn encore prod
```

