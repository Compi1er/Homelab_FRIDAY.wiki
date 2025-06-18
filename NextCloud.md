NextCloud Setup


Resources:


* Create the Datasets under a pool(s) of your choice.
    1. Datasets > add Dataset
    2. Add the following datasets:

**! NOTE ! Set the dataset preset drop-down on all except for postgresdata to "apps". Set postgresdata to "generic".**

        applications
            nextcloud
                appdata
                userdata
                postgresdata

* Next edit the permissions for the datasets so that Nextcloud will be able to access the file structure properly. It will not be able to use root
    1. Datasets > Applications > Permissions > Edit
    2. Change the ACL Editor 'Owner' and 'Group' to **www-data**
    3. Select Apply on both the **Apply Owner** and **Apply Group** tick boxes
    4. Under the ACL, change the **Group@ - www-data permissions** to full control
    5. Select **Apply Permissions Recursively** and **Apply Permissions to Child Datasets** tick boxes
    6. Select **Save Access Control List**

* Finalize permissions to allow access to the datasets through the pool
    1. System > Shell
    2. This is easier to run as root

        `sudo su`

    3. Now change owner using the following command

        `chown -R www-data:www-data /mnt/management`

    4. Verify the permissions change by changing directory to the location and running a list all

        `ls -la`

* Install Nextcloud through the TrueNAS apps
    1. Apps > Discover
    2. Search for Nextcloud
    3. Set a username and password for accessing the WebUI
    4. Add any APT packages wanted
    5. set Redis and Database passwords
    6. Under the storage config section make the following changes
        * Change the type to hostpath