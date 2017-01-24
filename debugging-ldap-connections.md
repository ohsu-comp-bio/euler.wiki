This script will help debug an ldap lookup.

```
# target user
export OHSU_USER=...the ldap user you want to look up...

# admin credentials
export LDAP_PASS=...the admin ldap password...
export LDAP_ADMIN_CN=...the admin cn=...

# ldap queries
export LDAP_BASE="ou=User Accounts,dc=ohsum01,dc=ohsu,dc=edu"
export LDAP_QUERY="(cn=$OHSU_USER)"
export LDAP_HOST=ldap.ohsu.edu
export LDAP_GROUP_BASE="OU=Distribution Groups,OU=Exchange,DC=ohsum01,DC=ohsu,DC=edu"
export LDAP_GROUP_QUERY="(memberOf=cn=$OHSU_USER)"

# search ldap
ldapsearch -x -w $LDAP_PASS -h $LDAP_HOST \
  -D "$LDAP_ADMIN_CN" \
  -b "$LDAP_BASE" \
  "$LDAP_QUERY"
```


reference material

```
# http://docs.openstack.org/admin-guide/identity-integrate-with-ldap.html
# http://docs.openstack.org/admin-guide/keystone-integrate-assignment-backend-ldap.html
# http://www.ibm.com/developerworks/cloud/library/cl-ldap-keystone/
# http://www.ibm.com/developerworks/cloud/library/cl-configure-keystone-ldap-and-active-directory/index.html
```
