## front end installation

### install apache2 and php7
    apt install apache2
    apt install php7.2
    apt install php7.2-mysqli php7.2-ldap php7.2-xml php7.2-curl

    # for resource manager
    apt install php7.2-zip
    apt install php7.2-gd
    apt install php-pear
    apt install php7.2-dev
    pear install pecl/solr
    # add extension=solr.so to your php.ini

### install openldap
    apt-get install slapd ldap-utils

for basic configuration of openldap see for example https://www.unixmen.com/install-openldap-in-ubuntu-15-10-and-debian-8/

### install keycloak

### get sources
checkout the sources and make accessible from /var/www/html the dashboard-builder/dashboard_frontend directory





