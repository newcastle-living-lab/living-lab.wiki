### Overview

The login page to the Living Lab platform, whilst basic, contains several elements of information. Most notably these are the platform version and technical changelog (which can also be found [here](http://app.livinglab.org.uk/changelog)) - and also the Headway integration which provides user-focused updates and notifications (which can also be found [here](https://headwayapp.co/newcastle-living-lab-release-notes?utm_medium=widget)). 

A default Living Lab instance has two user accounts: `admin` - which allows access to all features and `view` - which only permits access to Playlists. The default password for both accounts is `password`. 
In addition, there are two defined roles within the platform: `admin` and `view`. The `admin` role provides the user with full access to the platform including the Design, Present, Library, and Playlist functions. The `view` role provides the user with access only to the Playlist function.

### Developer Notes
The username and password are contained within the `config\users.json`file. Currently, the administration of usernames and passwords is a manual process and requires the editing of the `config\users.json` file in order to add, edit and remove login access using the following example:

```javascript
[
    {
        "username": "admin",
        "password": "password",
        "roles": [
            "edit",
            "view"
        ]
    },
    {
        "username": "view",
        "password": "password",
        "roles": [
            "view"
        ]
    }
]
```
Once the file is saved, any passwords are then encrypted to prevent them from being displayed in plain text. 
