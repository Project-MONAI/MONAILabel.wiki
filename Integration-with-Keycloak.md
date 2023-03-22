# Overview
This page explains how we can integration MONAI Label with [Keycloak](https://www.keycloak.org/) for User Authentication and Role Based Access.

# Installing Keycloak
1. [Before you start](https://www.keycloak.org/getting-started/getting-started-zip#_before_you_start)
1. [Download Keycloak](https://www.keycloak.org/getting-started/getting-started-zip#_download_keycloak)
1. [Start Keycloak](https://www.keycloak.org/getting-started/getting-started-zip#_start_keycloak)
1. [Create an admin user](https://www.keycloak.org/getting-started/getting-started-zip#_create_an_admin_user)
1. [Log in to the Admin Console](https://www.keycloak.org/getting-started/getting-started-zip#_log_in_to_the_admin_console)
1. [Create a realm](https://www.keycloak.org/getting-started/getting-started-zip#_create_a_realm) with Realm name `monailabel`
1. [Create a user](https://www.keycloak.org/getting-started/getting-started-zip#_create_a_user)
    * Create user with Username `monai`
    * Create user with Username `user`
1. [Log in to the Account Console](https://www.keycloak.org/getting-started/getting-started-zip#_log_in_to_the_account_console)
1. [Create Client](https://www.keycloak.org/getting-started/getting-started-zip#_secure_the_first_application) with Client ID as `monailabel-app`

## Add Groups/Roles
### Creating Roles
![image](https://user-images.githubusercontent.com/7339051/227003548-5879a282-bd4b-4385-8fc8-08e665ca56d0.png)

Create following roles:
1. `monailabel-admin` - all admins will be assigned with this role.
1. `monailabel-reviewer` - all reviewers will be assigned with this role.
1. `monailabel-annotator` - all annotators will be assigned with this role.
1. `monailabel-user` - all (normal) users will be assigned with this role.

> Name of the roles can be customized via [MONAI Label configs](https://github.com/Project-MONAI/MONAILabel/blob/main/monailabel/config.py).
![image](https://user-images.githubusercontent.com/7339051/227004465-4a97dcfa-c5f8-4b91-93bf-d4959d6b49a8.png)

### Create groups
Either you can create groups or assign roles to user directly.  However creating groups is recommended for easier management.
Create following groups:
1. `MONAILabel Admins` - will be assigned with this role.
1. `MONAILabel Reviewers` - all reviewers will be assigned with this role.
1. `MONAILabel Annotators` - all annotators will be assigned with this role.
1. `MONAILabel Users` - all (normal) users will be assigned with this role.
![image](https://user-images.githubusercontent.com/7339051/227005378-7e53d9ff-59a7-469d-8c0f-e599e4d26815.png)

### Assign roles
Assign corresponding roles to each of the groups.
<table>
<tr><th>Group</th><th>Role Mapping</th></tr>
<tr><td>MONAILabel Admins</td><td><ul><li>monailabel-admin</li><li>monailabel-reviewer</li><li>monailabel-annotator</li><li>monailabel-user</li></td></tr>
<tr><td>MONAILabel Reviewers</td><td><ul><li>monailabel-reviewer</li><li>monailabel-annotator</li><li>monailabel-user</li></td></tr>
<tr><td>MONAILabel Annotators</td><td><ul><li>monailabel-annotator</li><li>monailabel-user</li></td></tr>
<tr><td>MONAILabel Users</td><td><ul><li>monailabel-user</li></td></tr>
</table>

![image](https://user-images.githubusercontent.com/7339051/227005765-d9217e8b-9040-4250-a3fc-326657858c33.png)

### Assign user to group
Assign corresponding group to each of the users.
![image](https://user-images.githubusercontent.com/7339051/227031285-74ffe962-40da-4a88-aaa7-9e7df7fca07d.png)

### Verify roles for an user
Go to Role Mapping section and verify if user is having the required roles via group.  You can also assign direct roles if want to skip group.
![image](https://user-images.githubusercontent.com/7339051/227031958-b2a741f0-9d65-423a-8b6c-b3f19c17bde1.png)



# Enable Auth in MONAI Label
> Auth is enabled only from [0.7.0rc2](https://pypi.org/project/monailabel/0.7.0rc2/)
>
> Run `pip install monailabel>=0.7.0rc2 -U` to update/install latest monailabel

Following are corresponding [configs](https://github.com/Project-MONAI/MONAILabel/blob/main/monailabel/config.py) for Auth Related in MONAI Label

| Name                            | Type | Default                                 | Description                                             |
|---------------------------------|------|-----------------------------------------|---------------------------------------------------------|
| MONAI_LABEL_AUTH_ENABLE         | bool | False                                   | Enable or Disable Auth                                  |
| MONAI_LABEL_AUTH_REALM_URI      | str  | http://localhost:8080/realms/monailabel | Realm URI for Auth Server                               |
| MONAI_LABEL_AUTH_TIMEOUT        | int  | 10                                      | Connect Timeout (in seconds) to Auth Server             |
| MONAI_LABEL_AUTH_CLIENT_ID      | str  | monailabel-app                          | Client ID for Auth Server                               |
| MONAI_LABEL_AUTH_ROLE_ADMIN     | str  | monailabel-admin                        | Admin role name                                         |
| MONAI_LABEL_AUTH_ROLE_REVIEWER  | str  | monailabel-reviewer                     | Revierw role name                                       |
| MONAI_LABEL_AUTH_ROLE_ANNOTATOR | str  | monailabel-annotator                    | Annotator role name                                     |
| MONAI_LABEL_AUTH_ROLE_USER      | str  | monailabel-user                         | User role name                                          |
| MONAI_LABEL_AUTH_TOKEN_USERNAME | str  | preferred_username                      | Key name to fetch user name field from JWT token        |
| MONAI_LABEL_AUTH_TOKEN_EMAIL    | str  | email                                   | Key to fetch email field from JWT token                 |
| MONAI_LABEL_AUTH_TOKEN_NAME     | str  | name                                    | Key to fetch name from JWT token                        |
| MONAI_LABEL_AUTH_TOKEN_ROLES    | str  | realm_access#roles                      | Key to fetch roles assigned for the user from JWT token |

**For Windows:**
```bash
set MONAI_LABEL_AUTH_ENABLE=True
monailabel start_server -a sample-apps\radiology -s C:\Dataset\Radiology -c models segmentation_spleen
```

**For Ubuntu:**
```bash
export MONAI_LABEL_AUTH_ENABLE=True
monailabel start_server -a sample-apps/radiology -s ~/Dataset/Radiology -c models segmentation_spleen
```

>_**If you are using different ClientID or RealmURI etc.. make sure you to set the corresponding configs before starting the server.**_

![image](https://user-images.githubusercontent.com/7339051/227024184-bff8c0dc-0b6f-4c25-b0ac-41460c017716.png)

## API Access control
Visit http://127.0.0.1:8000/ on web-browser to understand which are roles have access to MONAI Label REST APIs.
![image](https://user-images.githubusercontent.com/7339051/227026915-c28b27aa-8809-4ae5-b7b4-66c6216e1796.png)


# Using 3D Slicer
Use latest version of 3D Slicer(https://download.slicer.org/).  Preview version is more preferred.

If you have already installed MONAI Label plugin, you have to uninstall existing one.
Please configure/install MONAI Label plugin in [developer mode](https://github.com/Project-MONAI/MONAILabel/tree/main/plugins/slicer#install-plugin-in-developer-mode).

## As normal user
Open 3D Slicer and switch to MONAI Label plugin.  When you refresh the MONAI Label server and if Auth is enabled, it will automatically prompt for login.  Enter user name and password.  In this case, you can try normal user.

![image](https://user-images.githubusercontent.com/7339051/227025544-074af277-e27e-4ae4-8b61-47c0747cb2d2.png)

As a normal user you can fetch new image and run inference.  However when you can save annotations or run training as normal user,  server will throw an error saying operation is not permitted.  And in such case you can reload MONAILabel Plugin (or restart 3D Slicer) to login as different user.

<img src="https://user-images.githubusercontent.com/7339051/227027441-90c5eff1-3b86-4159-9065-68dd93947677.png" alt="" width="500"/>


