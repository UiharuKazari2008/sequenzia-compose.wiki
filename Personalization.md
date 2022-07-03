<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>


# Login Logo
<img src="https://user-images.githubusercontent.com/15165770/177031562-aa499709-93ed-49b4-af83-29d55a53071e.png" width="512" />

To replace the login logo that appears next to the login options<br/>

**/common/config/user-config.json**
```json
  "login_logo_background": "https://cdn.discordapp.com/attachments/827315100998172693/895151683473113088/juzo1.png"
```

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

# Custom Server Images
To set custom images for server icons, create a new item in `server_avatar_overides` with the server ID as the key and the URL to the image as the value. These can be useful if your don't want the server images to be public or you want to provide an alternative image<br/>

<img src="https://user-images.githubusercontent.com/15165770/177031894-93afb0c4-7e15-4081-90d9-09884a4df83a.png" width="512" />

**/common/config/user-config.json**
```json
  "server_avatar_overides": {
    "849858527375523870": "https://cdn.discordapp.com/attachments/827315100998172693/895151684991451166/juzo2.png"
  }
```

# Set Administrator Information
**/common/config/user-config.json**
```json
  "site_name": "Sequenzia",
  "company_name": "Academy City Research",
  "company_email": "sequenzia@acr.moe",
  "support_lines" : [
    "Discord: Yukimi Kazari#6650",
    "Telegram: @YukimiKazari",
    "Twitter: @YukimiKazari"
  ]
```

# Set Mascot Image and Advanced Customizations
<img width="1024" src="https://user-images.githubusercontent.com/15165770/177055095-a5b1b211-b79b-455c-aac1-0b59b322029a.png">

_In the navigator the image will be fit within the page height and bottom left aligned_<br/>

<img width="1024" src="https://user-images.githubusercontent.com/15165770/177054878-c5135564-bc81-41a1-b75b-4036d91263fe.png">

_In the menu the image will be have a max width and of top left aligned with hidden overflow_<br/>

You can replace any assets on the web server by placing them in the `/sequenzia-web/public/` and they will be replaced at build time<br/>

The site mascot is by default is Aak and can be changed by adding a PNG to `/sequenzia-web/public/static/img/aak.png`<br/>
The image will be injected during the build process of the web service.

```shell
docker compose build --no-cache web
docker compose down && docker compose up
```