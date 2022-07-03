<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>

# Automated Actions
Here are a list of actions that are automatically handled by the framework
* User Profile Updates
* New Roles are added to permissions table
* Importing of new messages to database
* Handles deleted messages from Discord and database
* New, Update, and Delete of channels
  - Settings are inherited from its parent only once

# Channels
## Create new parent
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

# Layout Commands
All these commands must be run from the `#console` channel in discord as a admin<br/>
## Super
* List All Superclasses `juzo seq layout super list`
* Create New Superclass `juzo seq layout super create <Super ID> <URI> <Position> <Name - Accepts Spaces>`
  - Example: `juzo seq layout super create archive files 0 Archive Files`
* Update Superclass `juzo seq layout super update <Super ID> <Attribute> <Value>`
  - Accepted Attributes
    - id: Superclass ID
    - name: Superclass Name (Spaces Accepted)
    - position: Superclass Position (Number)
    - URI: Superclass URI Type
      - `gallery` - Image Gallery
      - `files` - Files List
      - `cards` - Card Layout
* Delete Superclass `juzo seq layout super remove <Super ID>`
  - **Will All remove all classes associated with that superclass, please reassign them prior**


# Permissions
## Setting up a new Role
1. Create the role in the "AuthWare Enabled" server you will be assigning it to users
  - This only needs to be done in AuthWare servers. There is no need to configure storage servers
2. Open `discord_permissons` table from the [admin console](http://127.0.0.1:6080)
3. Set a name for the permission
4. Commit
5. Set the role for the channels in `kanmi_channels`
