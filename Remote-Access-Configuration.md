<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>

If you are planning on accessing the server from outside the home or on your local network, you will need to follow these steps. 

# Configuration Files
```shell
./sequenzia config
```
```json
  "base_url": "https://DOMAIN_NAME_OR_IP/",
  "enable_impersonation": false,
  "use_secure_cookie": true
```
* Replace `DOMAIN_NAME_OR_IP` with your IP/Hostname/FQDN/Domain Name
* **Set enable_impersonation to false if your server will accessible outside your home network**
  - Failure todo so will allow anyone that knows your public discord ID to login as your account

```shell
./sequenzia env
```
```env
EXTERNAL_FQDN="DOMAIN_NAME_OR_IP"
CERT_EMAIL='SET_EMAIL_HERE@gmail.com'
```
* If you are not using the internal proxy server you can skip this step
* Set your email address to request certificates from Certbot

# Discord Redirects
You also need to update the OAuth2 Redirects
* Open [Discord applications](https://ptb.discord.com/developers/applications)
* Select AuthWare
* Go to OAuth2
* In Redirects, Click "Add Another"
* Paste the new URL inside the textbox
  - Same as the base_url and must end with `/discord/callback`

# Update
**If you are using a reverse proxy externally, run `./sequenzia mode "default"`**<br/>
```shell
./sequenzia build
./sequenzia start
```

# Trusted Certificates (Requires Proxy Enabled)
```shell
./sequenzia certs request
```
Once completed you will have trusted certificates<br/>

You will need to renew your certificates every 90 days by running the same command, try to run this command outside of the hours users may be online. It will momentarily restart the server.

You should now be able to access the host and login correctly