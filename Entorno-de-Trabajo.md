# Editor de Texto

Utilizamos [janus](https://github.com/carlhuda/janus), una distribución de [vim](). Primero tenemos que instalar vim  

    $ sudo apt-get install vim curl git ruby rake exuberant-ctags ack-grep
    $ curl -L https://bit.ly/janus-bootstrap | bash

# Rails

## Dependencias

    $ sudo gem install graphviz

## Ruby con rvm

    $ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
    $ curl -L https://get.rvm.io | bash -s stable --autolibs=enabled
    $ rvm install ruby-2.2.0
    $ rvm use ruby-2.2.0

## Bundler

Para trabajar en rails

    $ sudo gem install bundler

también se debe instalar sin sudo en la carpeta de la aplicación

# Ionic

## Dependencias

    $ sudo apt-get install g++
    $ sudo apt-get install zlib1g-dev

## Nodejs

Instalamos [node.js](https://nodejs.org/en/download/package-manager/)  

    $ curl --silent --location https://deb.nodesource.com/setup_4.x | sudo bash -
    $ sudo apt-get install --yes nodejs

## Bower

Instalamos [Bower](http://bower.io/)  

    $ sudo npm install -g bower

## Gulp

Instalamos [Gulp]()  

    $ sudo npm install -g gulp

## Sass

Instalamos [node Sass]()  

    $ sudo npm install -g node-sass

## Cordova

    $ sudo npm install -g cordova

## Ionic

Framework para el desarrollo de aplicaciones híbridas  

    $ sudo npm install -g ionic

# Heroku

heroku toolbelt  

    $ wget -O- https://toolbelt.heroku.com/install-ubuntu.sh | sh
