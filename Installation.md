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
    apt-get install slapd ldap-utils phpldapadmin

for basic configuration of openldap see for example https://www.unixmen.com/install-openldap-in-ubuntu-15-10-and-debian-8/

you need to define on LDAP the user roles used by snap4city that are: Manager, AreaManager, ToolAdmin, RootAdmin. The following are examples written in LDIF format (you may need to change the base DN with that of your LDAP installation)

    dn: cn=Manager,dc=ldap,dc=myorg,dc=org
    cn: Manager
    objectclass: organizationalRole
    objectclass: top
    roleoccupant: cn=user1,dc=ldap,dc=myorg,dc=org
    roleoccupant: cn=user2,dc=ldap,dc=myorg ,dc=org

    dn: cn=AreaManager,dc=ldap,dc=myorg,dc=org
    cn: AreaManager
    objectclass: organizationalRole
    objectclass: top
    roleoccupant: cn=user3,dc=ldap,dc=myorg,dc=org

    dn: cn=ToolAdmin,dc=ldap,dc=myorg,dc=org
    cn: ToolAdmin
    objectclass: organizationalRole
    objectclass: top
    roleoccupant: cn=user4,dc=ldap,dc=myorg,dc=org

    dn: cn=RootAdmin,dc=ldap,dc=myorg,dc=org
    cn: RootAdmin
    objectclass: organizationalRole
    objectclass: top
    roleoccupant: cn=root,dc=ldap,dc=myorg,dc=org

Moreover for each tool (Dashboard, ProcessLoader, Notificator, IOTDirectory, etc.) you need to define a posixGroup and put in this group the users that are allowed to use the tool. For example the following LDIF states that user1, user2, user3, user4 and root belong to group Dashboard and thus can use the Dashboard Builder.

    dn: cn=Dashboard,dc=ldap,dc=myorg,dc=org
    cn: Dashboard
    gidnumber: 501
    objectclass: posixGroup
    objectclass: top
    memberuid: cn=user1,dc=ldap,dc=myorg,dc=org
    memberuid: cn=user2,dc=ldap,dc=myorg,dc=org
    memberuid: cn=user3,dc=ldap,dc=myorg,dc=org
    memberuid: cn=user4,dc=ldap,dc=myorg,dc=org
    memberuid: cn=root,dc=ldap,dc=myorg,dc=org

note: the *memberuid* field is a case-sensitive string, so when adding a user make it lowercase (this does not happens with other fields referring to users)

Users are grouped in organizations, you need to define your own and make users belong to it, a user should belong to only one organization.

    dn: ou=MyOrg,dc=ldap,dc=myorg,dc=org
    objectclass: organizationalUnit
    ou: MyOrg
    l: cn=user1,dc=ldap,dc=myorg,dc=org
    l: cn=user2,dc=ldap,dc=myorg,dc=org
    l: cn=user3,dc=ldap,dc=myorg,dc=org
    l: cn=user4,dc=ldap,dc=myorg,dc=org
    l: cn=root,dc=ldap,dc=myorg,dc=org

A user may belong to specific groups of the organization, the following LDIF example defines group *Group1* in organization *MyOrg* and only user1 and user2 belong to this group.

    dn: cn=Group1,ou=MyOrg,dc=ldap,dc=myorg,dc=org
    cn: Group1
    member: cn=user1,dc=ldap,dc=myorg,dc=org
    member: cn=user2,dc=ldap,dc=myorg,dc=org
    objectclass: groupOfNames
    ou: MyOrg

We suggest to install phpldapadmin on your server to administer the users.

**Note:** if you are using a newer version of openldap it by default do not allow access to user listing to the anonymous user, some of the snap4city tools currently still use the anonymous user to query the ldap server. If tools fail when searching data on LDAP you can change the ldap configuration to allow read access to the anonymous user.

### install keycloak

### get sources
checkout the sources and make accessible from /var/www/html the dashboard-builder/dashboard_frontend directory
