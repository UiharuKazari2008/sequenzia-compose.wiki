<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>

Note all updated require a rebuild of the web server:<br/>
```shell
./sequenzia build web
```
**NOTE: Any changes will NOT trigger a "Application Update" and changes will not be loaded on client unless they use "Reinstall Kernel", Make your changes before you go public...**

# User Card Badge
<img width="522" alt="Screen Shot 2022-10-12 at 00 24 51" src="https://user-images.githubusercontent.com/15165770/195249795-a181e83b-7827-4cca-bd31-9da1f3412290.png"></img>

You can set users badges design in the user info card via "user_card_membership"<br/>
**Roles should be placed in the order of lowest permission first, Example: User, Manager, Admin**
```json
  "user_card_membership": [
    {
      "role": "user"
    },
    {
      "role": "read_nsfw",
      "text": "Approved"
    },
    {
      "role": "trusted",
      "text": "Trusted",
      "icon": "shield-check",
      "color": "white",
      "background": "#7803d6"
    },
    {
      "role": "file_manage",
      "text": "Moderator",
      "icon": "message-check",
      "color": "white",
      "background": "#00bad6"
    },
    {
      "role": "photo_manage",
      "text": "Moderator",
      "icon": "message-check",
      "color": "white",
      "background": "#00bad6"
    },
    {
      "role": "booster",
      "text": "Subscriber",
      "icon": "rhombus",
      "color": "black",
      "background": "gold"
    },
    {
      "role": "admin",
      "text": "Manager",
      "icon": "toolbox",
      "color": "white",
      "background": "#be1800"
    }
  ]
```
You only need to add the named permission, default is to inherit values from roles in discord
* role: Named Permission, System Roles can be used
* text: Text that will be displayed
* icon: Favicon 6.1 Pro Icon CSS Class Name, Should NOT start with `fa-`
  - [Favicon Icons Names can be found here](https://fontawesome.com/search?s=solid)
* color: CSS Color value for text and icon
* background: CSS Color, Gradient, or URL

# Login Backgrounds
**/common/config/user-config.json**
```json
  "login_image_overides": [
    "https://cdn.discordapp.com/attachments/722558566350979100/722662391187243028/serial_experiments_lain_anime_hd-wallpaper-73115.jpg",
    "https://cdn.discordapp.com/attachments/722558566350979100/722662492056060015/some-waifu-43.png",
    "https://cdn.discordapp.com/attachments/722558566350979100/797344614528974879/texture1.jpg",
    "https://cdn.discordapp.com/attachments/722558566350979100/797344591614312458/galaxy-wallpapers-11.jpg",
    "https://cdn.discordapp.com/attachments/722558566350979100/722662194201886720/Orange-Anime-Waifu-43.png",
    "https://cdn.discordapp.com/attachments/722558566350979100/722662285721468978/Print.jpg",
    "https://cdn.discordapp.com/attachments/722558566350979100/722661798381223966/IMG_0549.PNG",
    "https://cdn.discordapp.com/attachments/722558566350979100/722660750463598623/architecture-building-ceiling-248921.jpg",
    "https://cdn.discordapp.com/attachments/722558566350979100/722659026076434482/1489261001446.jpg",
    "https://cdn.discordapp.com/attachments/722558566350979100/722649949267034182/00002_Great_Wave_off_Kanagawa2.jpg",
    "https://cdn.discordapp.com/attachments/722558566350979100/722649945131450458/00030_wallhaven-547289.png",
    "https://cdn.discordapp.com/attachments/722558566350979100/722649912004706394/00082_IMG_0239.JPG",
    "https://cdn.discordapp.com/attachments/722558566350979100/722649805012336640/00066_IMG_0236.JPG",
    "https://cdn.discordapp.com/attachments/722558566350979100/722649647062974524/00042_876992d0e52d4a104363025986a85f33b8a02e1e_s2_n1.png"
  ]
```

# Discord Server Join Link
This is displayed at the bottom of login options to give someone the option to join your community server, This will be set as the `Requires a valid membership` link
**/common/config/user-config.json**
```json
  "discord_join_link": "https://konpeki.gay",
```

# Login Banner
```json
  "system_banner": "This instance is for development only and is setup for access with Azure/KONPEKI accounts. Please go to the production domain!",
```

# Customize Server Infomation
```json
  "hide_server_list": false,
  "hide_server_usage": false,
  "square_server_icons_about": true,
  "square_server_icons_sidebar": false,
  "square_user_icons_card": true,
  "square_user_icons_menu": false
```
* Hide Server List Completely
* Hide Server Usage Info
* Show Server icons as square (Sidebar/Footer)
* Show Server icons as square (About Dialog)
* Show User icons as square (User Cards)
* Show User icons as square (Menus and Toolbars)

# Custom Server Images
To set custom images for server icons, create a new item in `server_avatar_overides` with the server ID as the key and the URL to the image as the value. These can be useful if your don't want the server images to be public or you want to provide an alternative image. At this time the images only apply to Podcast cover images<br/>

<img src="https://user-images.githubusercontent.com/15165770/177031894-93afb0c4-7e15-4081-90d9-09884a4df83a.png" width="512" />

**/common/config/user-config.json**
```json
  "server_avatar_overides": {
    "849858527375523870": "https://cdn.discordapp.com/attachments/827315100998172693/895151684991451166/juzo2.png"
  }
```

# Set Site Information
**/common/config/user-config.json**
```json
  "site_name": "Sequenzia",
  "company_name": "Academy City Research",
  "company_email": "sequenzia@acr.moe",
  "dmca_email": "report-sequenzia@acr.moe"
```
# Site Logo
You can set your sites logo with `/sequenzia-web/custom/img/sequenzia-logo-nav.png` for full width and `/sequenzia-web/custom/img/sequenzia-logo-mini-2.png` for quarter width (Abriviation)<br/>
<img width="1024" src="https://user-images.githubusercontent.com/15165770/213001722-9678cf81-b3f1-40b6-a050-a123c3543390.png">
<img width="256" src="https://user-images.githubusercontent.com/15165770/213004474-d52c3346-eb1e-44ad-94ed-c69d6e2b027b.png">
* Red: Text Baseline, any text overhang should be bellow this line
* Blue: Required padding
* Green: Accent mark, The orange dot that is typically used on most instances

# Site Mascot Image
<img width="1024" src="https://user-images.githubusercontent.com/15165770/177055095-a5b1b211-b79b-455c-aac1-0b59b322029a.png">

_In the navigator the image will be fit within the page height and bottom left aligned_<br/>

<img width="1024" src="https://user-images.githubusercontent.com/15165770/177054878-c5135564-bc81-41a1-b75b-4036d91263fe.png">

_In the menu the image will be have a max width and of top left aligned with hidden overflow_<br/>

You can replace any assets on the web server by placing them in the `/sequenzia-web/custom/` and they will be replaced at build time<br/>

The site mascot is by default is Aak and can be changed by adding a PNG to `/sequenzia-web/custom/img/aak.png`<br/>
The image will be injected during the build process of the web service.

# Default Splash Images
All are placed in `/sequenzia-web/custom/img/`. The JuneOS slash will be set at the users banner (if set) and the Kongou Media splash will be the current active series that a user is watching.
* JuneOS - `bootlogo-inner.jpeg`
* Kongou - `kms-background.jpeg`
* Kongou Mascot Overlay - `kongou-group.png`

# Custom CSS Modifications
You can inject your own modifications into the following files:
* `/sequenzia-web/custom/css/instance-custom.css` (JuneOS/JulyOS)
* `/sequenzia-web/custom/css/instance-lite.css` (Legacy/Lite Mode)
* `/sequenzia-web/custom/css/instance-login.css` (Classic Login)
* `/sequenzia-web/custom/css/instance-login-new.css` (Current Login)
* `/sequenzia-web/custom/css/instance-ambient.css` (ADS/DWS Generated)