# Overview
This page explains how we can integration MONAI Label with [Keyclock](https://www.keycloak.org/) for User Authentication and Role Based Access.

# Installing Keyclock
1. [Before you start](https://www.keycloak.org/getting-started/getting-started-zip#_before_you_start)
1. [Download Keycloak](https://www.keycloak.org/getting-started/getting-started-zip#_download_keycloak)
1. [Start Keycloak](https://www.keycloak.org/getting-started/getting-started-zip#_start_keycloak)
1. [Create an admin user](https://www.keycloak.org/getting-started/getting-started-zip#_create_an_admin_user)
1. [Log in to the Admin Console](https://www.keycloak.org/getting-started/getting-started-zip#_log_in_to_the_admin_console)
1. [Create a realm](https://www.keycloak.org/getting-started/getting-started-zip#_create_a_realm) with Realm name `monailabel`
1. [Create a user](https://www.keycloak.org/getting-started/getting-started-zip#_create_a_user)
    * Create user with Username `admin`
    * Create user with Username `user`
1. [Log in to the Account Console](https://www.keycloak.org/getting-started/getting-started-zip#_log_in_to_the_account_console)
1. [Create Client](https://www.keycloak.org/getting-started/getting-started-zip#_secure_the_first_application) with Client ID as `monailabel-app`

## Add Groups/Roles
Create following roles
1. `monailabel-admin` - all admins will be assigned with this role.
1. `monailabel-reviewer` - all reviewers will be assigned with this role.
1. `monailabel-annotator` - all annotators will be assigned with this role.
1. `monailabel-user` - all (normal) users will be assigned with this role.

> Name of the roles can be customized via [MONAI Label configs](https://github.com/Project-MONAI/MONAILabel/blob/main/monailabel/config.py).

## Add Users and assign roles
# Enable Auth in MONAI Label
# Using 3D Slicer
## As normal user
## As Admin
