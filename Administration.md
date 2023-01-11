<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>
**READ THE FUCKING MANUAL**

# Automated Actions
Here are a list of actions that are automatically handled by the framework
* User Profile Updates
* New Roles are added to permissions table
* Importing of new messages to database
* New, Update, and Delete of channels
  - Settings are inherited from its parent only once
  - New parents need to be configured or created by the create-parent command

# Service Manager Commands
## Start, Stop, Restart
You can start, stop, or restart the services using:
```shell
./sequenzia start
./sequenzia stop
./sequenzia restart
./sequenzia reset
```
'reinit' is the same as stop start as it brings everything down and restarts

## Operator Modes
You can set the operator mode to control what subset of features and services are enabled
```shell
./sequenzia mode
```
If you do not specify a option it will print the current mode, Use `append` to add new modes otherwise the mode name will overwrite the current mode.<br/>


### Specific operation modes
You can use shorthand options to start specific configurations `./sequenzia start <name>`:
* core - Only Database, MQ, AuthWare, and Framework
* external - Expose the Datebase and MQ ports to host OS
* uploader - Only Framework and FileWorker
  - Please refer to "Multiple Uploaders" page for usage of this mode
* manager - NoVNC web desktop to access the internal network
* proxy - LANTIS FireStore Express (Nginx Frontend Proxy - Required for remote access and SSL)
* router - LANTIS EasyLink Router (Required for protected remote access)
* samba - Adds a Samba File Server to the Upload directorys
* cms-* - Content Management Systems such as Twitter, Pixiv, RSS, Danbooru Import, Web Parser, etc.
  - Please refer to "CMS Setup" page for usage of this mode

## Update
Update Sequenzia to the latest published version
```shell
./sequenzia update
```
To access the latest pre-release you can use (Expect bugs) 
```shell
./sequenzia prerelease
```

## Logs
```shell
./sequenzia logs
```
Prints the live logs from the server
## Generate new self-signed certificates
Required every 365 Days sense installation (Blame Apple)
```shell
./sequenzia certgen
```
## Rebuild
To install a new base image or if you update the base config files or packages (not user-config.json)
```shell
./sequenzia fbuild
```
To only rebuild a module run where `web` is the name of the module
```shell
./sequenzia build web
```
## Backup and Upload
You can backup and upload the database using (System must be operational when doing uploads)
```shell
./sequenzia upload
```

# Releasing new version from Prerelease to Production
```shell
# This should be ran from the production or current active development hosts internal or external SQL Server
mysqldump --lock-tables=false --single-transaction=true --no-data -u 'backupUser' -p'Password' kanmi_system > base_v20.sql
```
* Download the base_v20.sql and compare to Git version in IntelliJ
* Remove All Views and replicate the initialization lines from the last base SQL file.
* Check for any new columns or major updates that need to be placed in the compliance file
* Do not blindly just pull the structure and commit it, check it
* Ensure all CSS and JS files are compiled
```shell
./sequenzia fbuild && ./sequenzia publish
```


# Enable Insights Display
<img width="531" alt="Screen Shot 2022-07-04 at 16 06 16" src="https://user-images.githubusercontent.com/15165770/177211909-8d8d4e1c-cffd-42db-9e78-5ccc6480cc4f.png">

Request Framework to create a new insight element in the Homepage<br/>
<img src="https://user-images.githubusercontent.com/15165770/177210395-00eb5464-2f6e-4e8a-86dc-59f691bedd10.png" width="600" /><br/>
You should see a new message appear in Homepage, this will be updated every 5 minutes. This will report statues of:
* Uptime (Shard Uptime aka Connection)
* Managed Servers
* Undelivered Messages
  - Messages that failed to send to there destination and are waiting in the message queue
  - If you enable the discord backed undelivered channel this will put them in discord for easy access
* Number of Files and Total usage
* Backup Sync Status and Pending Items per Host
  - New row is added when a active backup is occurring and shows its status (reported)
* I/O Engine Status
  - Active Requests - Discord REST API Queue 
  - Active Jobs - RabbitMQ Incoming Job Queue
  - Registered Active Warning and Faults for Congested/Backlogged MQ
* Disk Usage by Entity
  - Requires the Kanmi Status System to be installed on host(s)
  - Registered Active Warning and Faults for Low/Full Disks
* Service Watchdog
  - Requires the Watchdog to be configured
  - Shows the status of watched entities
  - Registered Active Warning and Faults for dead and restarted systems
* Twitter CMS Flow Control Queue
  - Requires Twitter CMS to be configured and account(s) with flow control enabled
  - Shows Like, Retweet, LikeRT, Send actions that are in flow control
  - Registered Active Warning and Faults for Under/Over Flow if enabled
* Custom Image if set
  - user-config.json : `"Discord_Insights_Custom_Image_URL": { "default": "https://...." }`
* Each MQ that has more then 100 items in the Queue will show when necessary

**Data is sourced from the database, but the enablement of insights is done in `common/persistent/discord/state` and must be moved to a new host**

# Layout Commands
![Untitled-1](https://user-images.githubusercontent.com/15165770/177053365-2bef0883-215b-435a-9b65-0ef27424a09e.png)

All these commands must be run from the `#console` channel in discord as a admin<br/>
## Superclasses
Superclasses are parents to classifications and are used as a way to group classifications, Example being grouping all image classes together
* List All Superclasses `juzo seq layout super list`
* Create New Superclass `juzo seq layout super create <Super ID> <URI> <Position> <Name - Accepts Spaces>`
  - Example: `juzo seq layout super create archive files 0 Archive Files`
* Update Superclass `juzo seq layout super update <Super ID> <Attribute> <Value>`
  - Accepted Attributes
    - id: Superclass ID
    - name: Superclass Name (Spaces Accepted)
    - position: Superclass Position (Number)
    - uri: Superclass URI Type
      - `gallery` - Image Gallery
      - `files` - Files List
      - `cards` - Card Layout
* Delete Superclass `juzo seq layout super remove <Super ID>`
  - **Will All remove all classes associated with that superclass, please reassign them prior**
## Classifications
Classifications group together channels, Example being grouping all anime channels in the images super class
* List All Classes `juzo seq layout class list`
* Create New Class `juzo seq layout class create <Super ID> <Class ID> fa-<Favicon Icon> <Position> <Name - Accepts Spaces>`
  - [Favicon Icons Names can be found here](https://fontawesome.com/search?s=solid)
  - Example: `juzo seq layout class create archive backups fa-briefcase 0 My Backups`
* Update Class `juzo seq layout class update <Class ID> <Attribute> <Value>`
  - Accepted Attributes
    - id: Class ID
    - super: Superclass ID
    - icon: Favicon 6.1 Pro Icon CSS Class Name, Should always start with `fa-`
      - [Favicon Icons Names can be found here](https://fontawesome.com/search?s=solid)
      - Click the icon in the search results to see the details dialog
      - ![image](https://user-images.githubusercontent.com/15165770/177020978-2a2acad3-9ed4-4635-8669-d9e5e22e597a.png)
    - name: Class Name (Spaces Accepted)
    - position: Class Position (Number)
    - uri: Class URI Type (If left blank it will reset to its parent)
      - `gallery` - Image Gallery
      - `files` - Files List
      - `cards` - Card Layout
* Delete Class `juzo seq layout class remove <Class ID>`
## Channels
**WARNING: Channels with the same name in discord and with in the same class will result in a conflict when trying to access it with a JFS Path, channels should not have the same name within the same class.**<br/>
Manage channel data
* List All Chanels `juzo seq layout channel list`
* Update Channel Data `juzo seq layout channel update <Channel ID> <Attribute> <Value>`
  - You can mention the channel as the Channel ID, If its part of the main server you will need to copy its ID
  - Accepted Attributes
    - class: Class ID
    - name: Channel Display Name (Spaces Accepted) - Sequenzia Only, Overrides Discords Channel Name
    - title: Page Title Override (Spaces Accepted) - Sequenzia Only
    - folder: Watch Folder on FileWorker Upload Directory (Spaces Accepted) - FileWorker Only
    - media_group: Assigned Media Group Library - Requires IntelliDex
      - Requires media library to be configured
    - read: Set Read Access Role (Mentioned Role/Role ID/Named Permission)
      - You can mention the role, give the ID of the role, or the named permission
    - write: Set Write Access Role (Mentioned Role/Role ID/Named Permission)
      - You can mention the role, give the ID of the role, or the named permission
    - manage: Set Manage Access Role (Mentioned Role/Role ID/Named Permission)
      - You can mention the role, give the ID of the role, or the named permission
    - notify: Notification Channel
      - Any New Messages will result in a embed being posted here by the Framework Bot
    - vcid: Virtual Channel ID (Number) - See Virtual Channels for details
    - uri: Class URI Type (If left blank it will reset to its parent)
      - `gallery` - Image Gallery
      - `files` - Files List
      - `cards` - Card Layout
    - autofetch: Automatically download files once uploaded to channel
      - Accept "true" or "false"
* Create New Parent Channel with Correct Persimmons `juzo seq layout channel create-parent [Server ID] <Parent Name>`
  - Server ID is not required but if you need to create a parent in a another server put its ID before the name
  - Spaces Accepted in Channel Name
## Virtual Channel Groups
<img width="386" src="https://user-images.githubusercontent.com/15165770/177055250-e166d59f-c603-4232-b5b1-68054e8d09a1.png">
<img width="386" src="https://user-images.githubusercontent.com/15165770/177055321-8eae4270-3a75-48d1-9ed9-72ebe3bb1a2e.png"><br/>
Virtual Channel Groups can be used to group together channels, VCG can group channels from multiple server's into one<br/>

* Examples
  - Simular channels
  - Merge channels that are cross-server
  - Large amounts to data that would be to difficult to move

Visually it appears as a single channel but can be expanded to go to the individual channels.<br/>

The path name will use virt_<VCID> `JZ1:/art/virt_100` but individual channels will use standard path names `JZ1:/art/werewolf-game`<br/>

The full path is always displayed when accessing a individual channel<br/>
<img width="800" src="https://user-images.githubusercontent.com/15165770/177055425-63ac7f3d-e1d1-4e3a-9e03-d342529978ac.png"><br/>

* List All Virtual Channel Groups `juzo seq virtual_channel list`
* Update Virtual Channel Groups Data `juzo seq layout virtual_channel update <VCID> <Attribute> <Value>`
  - Accepted Attributes
    - id: Virtual Channel ID
    - name: Channel Display Name (Spaces Accepted)
    - description: Channel Description (Spaces Accepted)
    - uri: Class URI Type (If left blank it will reset to its parent)
      - `gallery` - Image Gallery
      - `files` - Files List
      - `cards` - Card Layout
* Create New Virtual Channel Group `juzo seq layout virtual_channel create <VCID> <Name>`
  - VCID must be unique
  - Spaces Accepted in Channel Name
* Delete Virtual Channel Group `juzo seq layout virtual_channel remove <VCID>`

## Names Roles / Permissions
Named Roles are the actual roles that control what users to access from Sequenzia
* List All Named Roles `juzo seq roles list`
* Assign Name to Role `juzo seq roles assign <Role ID> <Name>`
  - You can mention the role or provide the role ID
  - Named Permission does not have to exists already
  - Name must not have spaces

## Manual Database Configuration Tasks
<details>
  <summary>Manual Database Configuration</summary>

**Create new parent**
1. Create the new parent in Discord
2. Assign the permissions below, there is no need to add named permissions (they are just for assignment and mapping)
<details>
  <summary>Roles</summary>

**Permissions**</br>
These permissions should be set for any parent/channel, Best practice is to set up parents so children do the correct permissions

**System Engine**
* General
  - View Channels
  - Manage Channels
* Membership 
  - Send Messages
  - Send Messages in Threads
  - Create Public/Private Threads
  - Embed Links
  - Attach Files
  - Add Reactions
  - Manage Messages
  - Manage Threads
  - Read Message History
* Voice
  - Connect
  - Speak

**Admin Mode**
* General
  - View Channels
  - Manage Channels
* Membership 
  - Add Reactions
  - Manage Messages
  - Manage Threads
  - Read Message History

**Data Reader**
* General
  - View Channels
* Membership
  - Read Message History
* Voice
  - Connect

</details>

3. Open `kanmi_channels` table from the [admin console](http://127.0.0.1:6080)
![image](https://user-images.githubusercontent.com/15165770/176554938-cccf553b-2da9-4524-9b84-8b250cef913c.png)

4. Set settings
  - `nice_name` is the display name override for Sequenzia
  - `nice_title` is the page title override for Sequenzia
  - `classification` is the class or folder in Sequenzia
  - `uri` is the page type override for Sequenzia
  - `watch_folder` is the folder name in the Upload folder in the FileWorker
  - `notify` is a channel that it will post a message to any time a new item is added to that channel
  - `autofetch` will automatically download any file that is uploaded to that channel to the FileWorker download directory
  - `role`, `role_write`, `role_manage` are the access controls for that channel
  - `virtual_cid` is a virtual channel group ID that this channel is a member of
  - Everything else is not used or is written by discord and should not be updated
5. Commit

**Setting up a new named role**
1. Create the role in the "AuthWare Enabled" server you will be assigning it to users
  - This only needs to be done in AuthWare servers. There is no need to configure storage servers
2. Open `discord_permissons` table from the [admin console](http://127.0.0.1:6080)
3. Set a name for the permission
4. Commit
5. Set the role for the channels in `kanmi_channels`
</details>

# Media Libraries
<img src="https://user-images.githubusercontent.com/15165770/178427447-05859fe8-7b0b-4dc4-ab29-0cdba75429f0.png" width="320" /><br/>
Media Libraries are a new feature to provide a way to access and browse tv and movies that are stored in JuneFS<br/>
This is now the new home of the Kongou Media Project<br/>
<img width="800" src="https://user-images.githubusercontent.com/15165770/178428063-0f472f39-b911-43c4-969e-42f4fd771eda.png"><br/>
<img width="800" src="https://user-images.githubusercontent.com/15165770/178428252-1bc2548a-35de-4a74-a1c9-e959ff746541.png">

## Metadata Guidelines
**IntelliDex must be running in order to get metadata for media (Docker Compose has it enabled by default)**<br/>
Metadata is searched from [The Movie DB](https://www.themoviedb.org/) and uses the filenames as a search string and episode identifier.<br/>

Its good practice to search for the show on the movie database first to determine how you should name your files and if the name will link to the series or movie, Typically the English name should always be used.<br/>

**Before you being to configure media libraries, please ensure your file names are like so:**<br/>
* SHOW NAME - ## - Extra Text.mp4
* SHOW NAME - S##E## - Extra Text.mp4
* SHOW NAME - ##x## - Extra Text.mp4

Use a tool such as [Xnview](https://www.xnview.com/en/xnview/) to rename files with a template.<br/>

## Search Match Correction
If a series is incorrectly identified, you can search the name of the series and get its ID from the URL like so:<br/>
![image](https://user-images.githubusercontent.com/15165770/178732127-b8e483b1-697e-47d6-9355-b526e36bade8.png)<br/>

You then check the IntelliDex console to see what the search query was and use the `juzo seq library show_map create <Show ID> <search string>`<br/>
Search String will always be lowercase<br/>

## Encoding Guidelines
Videos must be encoded and encapsulated in a format that most web browsers can handle (In a later version of the FileWorker it will be able to automatically do the encoding for you.)<br/>
[Supported formats can be found here](https://www.chromium.org/audio-video/)<br/>
![image](https://user-images.githubusercontent.com/15165770/179047468-e24ac86a-64cc-499b-b025-a322fe91ef6e.png)<br/>

### 4K Video Playback
KMS has theoretical support for UHD Playback and has not been tested, The main limitation is the non-standardizing of any codec across platforms.
* HEVC only works on Apple and bleeding edge PC with Chrome so is pretty much off the table
* AV1 is supported pretty well except for mobile
* VP9 is a Google Codec that has wide support but does not have a wide support for encoding and requires specific software to do the encoding
* AVC is universal, but the file sizes would be impractical

So, if 4K is your goal then pick a platform that you're going to support or only offer downloads to content. but at this time not much development time will be allotted to UHD as KMS is not the main part of Sequenzia nor do I have content that requires UHD playback.

## Configuration Commands
Typical Proccess to make a new group: Create New Media Group > Update Channel "media_group" attribute to the group name > Restart IDEX (Or Wait)
### Manage Media Groups
* List All Media Groups `juzo seq library group list`
* Create New Media Group `juzo seq library group create <Group> fa-<Favicon Icon> <Type> <Name - Accepts Spaces>`
  - Media Library Types
      - `series` - TV Series
      - `movie` - Movies
  - [Favicon Icons Names can be found here](https://fontawesome.com/search?s=solid)
  - Example: `juzo seq library group create anime fa-tv series Anime`
* Update Media Group Data `juzo seq library group update <Group> <Attribute> <Value>`
  - Accepted Attributes
    - name: Library Display Name (Spaces Accepted)
    - icon: Favicon 6.1 Pro Icon CSS Class Name, Should always start with `fa-`
      - [Favicon Icons Names can be found here](https://fontawesome.com/search?s=solid)
    - nsfw: Should include Adult content in searches (true or false)
    - type: Media Library Type
      - `series` - TV Series
      - `movie` - Movies
    - description: Library Description (Spaces Accepted)
* Delete Media Group `juzo seq library group remove <Group>`

### Show / Movie Settings
* List All Shows `juzo seq library show list`
* Retry Search `juzo seq library show retry <Search>`
* Update Show `juzo seq library show update <Group> <Attribute> <Value>`
  - Accepted Attributes
    - nsfw: Mark as Uncensored (True or False)
    - subtitled: Mark as Subtitled or Non-Native Language
    - poster: Replace the poster image (Discord CDN Partial URL - Remove "https://media.discordapp.net/attachments/" fro mthe URL)
    - background: Replace the background image (Discord CDN Partial URL - Remove "https://media.discordapp.net/attachments/" fro mthe URL)

### Metedata Maps
* List All Manual Maps `juzo seq library map list`
* Crate Manual Map `juzo seq library map create <Show ID> <search string - Spaces Accepted>`
  - Search Strings are always lowercase
*  Delete Manual Map `juzo seq library map remove <search string - Spaces Accepted>`


# Enable Weather API for Ambient Displays
Get a free [Openweathermap API Key](https://home.openweathermap.org/api_keys)
**/common/config/user-config.json**
```json
  "weather_key": "XXXXXX"
```
# Delayed FileWorker Uploads
If the FileWorker is onboarding files before they have written to disk, or want to prevent an upload immediately you can prefix the filename with `HOLD-` to prevent any processing<br/>
<img width="800" src="https://user-images.githubusercontent.com/15165770/178738244-97701c94-5b31-45fe-a21d-c0801033bd3d.png"><br/>

# Priority FileWorker Uploads
When the standard upload queues are backlogged due to high traffic, you can prepend filenames with `PRIORITY-` to upload the files via the priority MQ. You can also make specific channels priority by adding/creating an array as "priority_channels" in the fileworker global_config JSON in the database


# Toggle CDS Passport Checks
By default any file stream requests (legacy server-assisted file recompilation) require a valid and logged in session, this is to prevent link sharing to external non-members. This can delay the response time of downloads and in the case that you are using Podcast URLs, this can break clients that are not going to wait for the login to complete with a static key.

**Disabling CDS Passport Checks will effectivly mean that anyone with a URL can access a file no matter if they have rights to or are a member of the community**<br/>

**/common/config/user-config.json**
```json
  "bypass_cds_check": true
```

# LANTIS Router Commands
You can manage the internal EasyLink Router from the sequenzia command<br/>
* start - Start all connections
* stop - Drop all connections
* keygen-master - Generate a new login and transport key
* keygen-setup - Generate a new setup key for initial config
* pubkeys - Display the current public keys
* new - Create a new connection config file
* remove - Delete a connections config files
* config - Edit the connections config files

When updating setup keys you will need to install them on your hosts manually, master keys are exchanged automatically on login

# External CORS Proxy
Sequenzia uses client-side dynamic file re-compilation to provide large files. Large files are broken into many parts and must be downloaded from discord, sadly discord does not allow cross origin requests... So sequenzia has an endpoint to proxy these requests. If you want to place this endpoint on the edge of your front end proxy this will massively improve download speed and times.

Create a new site and use the following configuration. Please setup HTTPS once installed.
```nginx
server {
  listen 80;
  listen [::]:80;
  
  server_name cdn.seq.moe;
  root /var/www/lantis.acr.moe;
  location /attachments {
        proxy_set_header origin cdn.discordapp.com;
        proxy_buffering off;
        proxy_connect_timeout 600;
        proxy_send_timeout 60000;
        proxy_read_timeout 600;
        send_timeout 60000;
        add_header 'Access-Control-Allow-Origin' '*';
        proxy_hide_header Content-Disposition;
        proxy_pass https://cdn.discordapp.com/attachments; }

    location /full_attachments {
        proxy_set_header origin cdn.discordapp.com;
        proxy_buffering off;
        proxy_connect_timeout 600;
        proxy_send_timeout 60000;
        proxy_read_timeout 600;
        send_timeout 60000;
        add_header 'Access-Control-Allow-Origin' '*';
        proxy_hide_header Content-Disposition;
        proxy_pass https://cdn.discordapp.com/attachments; }

    location /media_attachments {
        proxy_set_header origin media.discordapp.net;
        proxy_buffering off;
        proxy_connect_timeout 600;
        proxy_send_timeout 60000;
        proxy_read_timeout 600;
        send_timeout 60000;
        add_header 'Access-Control-Allow-Origin' '*';
        proxy_hide_header Content-Disposition;
        proxy_pass https://media.discordapp.net/attachments; }
}
```
**/common/config/user-config.json**
```json
  "proxy_host": "http://cdn.seq.moe"
```
- Replace `https://cdn.seq.moe` with the URL to access the pipe on your reverse proxy

# Installing Applications (juneAPP)
Sequenzia is now adding support for application to expand its abilities outside of just a file manager and more to a full platform.

## Type 0
These Applications are just shortcuts to launch web sites and do not require any advanced work to implement<br/>
To Setup a new shortcut, just add a new object to `web_applications`.

**/common/config/user-config.json**
```json
  "web_applications": {
    "seq_beta" : {
      "name": "Seq Beta",
      "icon": "fa-rectangle-code",
      "read_roles" : [
        "user"
      ],
      "url": "https://beta.seq.moe/",
      "embedded": false
    }
  }
```
- Application ID: `seq_beta`
  - Display Name
  - Display Icon
    - Favicon Pro Icon Class Name
    - [Favicon Icons Names can be found here](https://fontawesome.com/search?s=solid)
  - Read Access Role
    - Named Role to access this shortcut
  - URL that will be launched
  - `embedded: false` Indicates this is Type 0 and is does not comply with the juneAPP v1 Standard

## Type 1
Type 1 applications are "Proxied juneAPP"'s that are specifically built to provide data is a manner that Sequenzia can accept.<br/>
To get started with development of a new PJA, please refer to [this example application](#).<br/>
At this time ACR only has one PJA and that is the XM Manager application for Lizumi<br/>

To Setup a new PJA, just add a new object to `web_applications`.

**/common/config/user-config.json**
```json
  "web_applications": {
    "radio_manager" : {
      "name": "XM Manager",
      "icon": "fa-radio-tuner",
      "read_roles" : [
        "admin"
      ],
      "url": "http://192.168.XXX.XX:3000",
      "query": [["key", "XXXXXXXXXXXXXX"]],
      "embedded": true
    }
  }
```
- Application ID: `radio_manager`
  - Display Name
  - Display Icon
    - Favicon Pro Icon Class Name
    - [Favicon Icons Names can be found here](https://fontawesome.com/search?s=solid)
  - Read Access Role
    - Named Role to access this shortcut
    - The Application will get user data encoded in its header containing profile and named roles
  - URL to launch the application
    - This is should typically be the base URL as the application should be handling the boot process
  - A Array of URL Query comments that should be appended to all requests, Like API Keys
  - `embedded: true` Indicates this is Type 1 and is will provide data according to the v1 standard

## Type 2
_Not Implemented Yet but will be extensions of the Sequenzia and will have root access to the core_