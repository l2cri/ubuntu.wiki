Apache install

{{{
#!

sudo apt-get install apache2
}}}

Restart Apache 
{{{
#!

sudo service apache2 restart
}}}
Php5 install (Repo 5.6 version)
{{{
#!
sudo add-apt-repository ppa:ondrej/php5-5.6
sudo apt-get update
sudo apt-get install python-software-properties

sudo apt-get install php5
}}}

Modules php5
{{{
#!

sudo apt-get install php5-mysql
}}}
{{{
#!

sudo apt-get install php5-mcrypt

}}}
{{{
#!

sudo php5enmod mcrypt php5-curl
}}}
{{{
#!

sudo apt-get install php5-xdebug
}}}
{{{
#!

sudo apt-get install php5-sqlite
}}}

Mysql Server
{{{
#!

sudo apt-get install mysql-server
}}}

PhpMyAdmin 
{{{
#!

sudo apt-get install phpmyadmin
}}}
Sphinx download
[[http://sphinxsearch.com/downloads/release/|Download]]

Node JS
{{{
#!
curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs

sudo apt-get install -y build-essential
}}}
