<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>

---

If you are planning on accessing the server from outside the home or on your local network, you will need to follow these steps. 

# Configuration Files
## /common/config/user-config.json
```json
  "Base_URL": "http://127.0.0.1:3000/",
  "discord_redirect_base": "http://127.0.0.1:3000/",
  "enable_impersonation": false,
  "use_secure_cookie": false
```
* Replace `127.0.0.1` with your IP/Hostname/FQDN/Domain Name
* If you plan on putting this behind a HTTPS Reverse Proxy
  - Replace `http` with `https`
  - Remove`:3000` 
  - Set `"use_secure_cookie": true`
* **Set enable_impersonation to false if your server will accessible outside your home network**
  - Failure todo so will allow anyone that knows your public discord ID to login as your account

# Discord Redirects
You also need to update the OAuth2 Redirects
* Open [Discord applications](https://ptb.discord.com/developers/applications)
* Select AuthWare
* Go to OAuth2
* In Redirects, Click "Add Another"
* Paste the new URL inside the textbox
  - Same as the Base_URL and must end with `/discord/callback`

![image](https://user-images.githubusercontent.com/15165770/176834233-029ede60-509d-4ea4-9e11-69be7a1d3f61.png)

# Update
If you are using the admin desktop
```shell
docker compose -f docker-compose.yaml -f docker-compose-manager.yaml restart
```
if not then
```shell
docker compose restart
```

You should now be able to access the host and login correctly