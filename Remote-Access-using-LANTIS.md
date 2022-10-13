<img src="https://user-images.githubusercontent.com/15165770/176505424-2e88c783-7294-48d9-bb0d-ce8da8ae0302.png" width="320" /><br/>

If you want to setup remote access without port forwarding or any remote host setup, you can use LANTIS with Sequenzia.

# What is LANTIS
LANTIS or Lain's Anonymous Networking System uses OpenSSH to create a multilayer encrypted connection between your network and a (disposable) remote host that only needs OpenSSH installed. This removes the need to setup any VPN, Port Forwarding, or request security policy changes. If you can access the Internet you can use LANTIS. [More information about the project can be found here](https://github.com/UiharuKazari2008/LANTIS)<br/>

# Prerequisites
* Remote Host with Public IP
  - You can use Digital Ocean, Vultur, or any VPS provider
* Root Login to the Remote Host
  - You can use a unprivileged user but you will not be able to use ports under 1024
* ***(Optional)*** Domain Name
  - If your really going cheap you can use FreeDNS

# Setup Remote Host
On your local server:
```shell
./sequenzia router keygen-setup
ssh-copy-id USERNAME@REMOTE_HOST -i common/keys/setup.key.pub
```
1. Generate a new setup keypair
2. Copy the SSH keypair to the remote server
  - You will need to login with that accounts password
  - If you have public key auth, then you already know what your doing


# Configure Router Connections
```shell
./sequenzia router config
```
```shell
CONNECTION_NAME="SequenziaWeb"
ENABLED="true"

REMOTE_HOST="X.X.X.X"
REMOTE_PORT="22"
REMOTE_USER="root"
REMOTE_SETUP="true"
LOCAL_OPEN="true"

LOCAL_USER="root"
LOCAL_PORT="65200"
REMOTE_LPORT="65301"

#FORWARD_PORTS="3000:sequenzia.acr:3000"
FORWARD_PORTS="80:frontend.acr:80 443:frontend.acr:443"
FORWARD_PUBLIC="true"

# Comment out if you do not use UFW
CONNECT_REMOTE_COMMANDS="ufw allow 3000/tcp"
DISCONNECT_REMOTE_COMMANDS="ufw delete allow 3000/tcp"
DROPPED_REMOTE_COMMANDS=""
```
* Update the `REMOTE_HOST`, `REMOTE_USER`, and `REMOTE_PORT` to your remote host
* Leave `LOCAL_USER`, 'LOCAL_PORT', and `LOCAL_LPORT` as default
* The default is to use the local proxy web server for HTTPS, If your remote host has as reverse proxy server then use the above line and comment out `FORWARD_PUBLIC`
* `CONNECT_REMOTE_COMMANDS` and `DISCONNECT_REMOTE_COMMANDS` can be commented out if you are not using UFW Firewall
  - You can add commands delimited by `;`

# Configure Sequenzia
```shell
./sequenzia config
```
```json
  "base_url": "https://DOMAIN_NAME_OR_IP/",
  "enable_impersonation": false,
  "use_secure_cookie": true
```
* Replace `DOMAIN_NAME_OR_IP` with your IP/FQDN/Domain Name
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

# Update and Start
Set the operator mode (append any extra modes), and restart the server
```shell
./sequenzia mode "default proxy router"
./sequenzia build
./sequenzia start
./sequenzia logs lantis-router
```
Once started you should see a `Linked!` and a `Accepted publickey for root from 127.0.0.1`, If you have a connection looping and not connecting then you may want to verify the following:
* Is the SSH Port open on the remote host?
* Is there a Firewall on the remote host?
* Did you put the public key in the correct place?

<img width="985" alt="Screen Shot 2022-10-13 at 03 50 17" src="https://user-images.githubusercontent.com/15165770/195535351-db065e45-f9bf-45d7-a396-f5508d3df843.png">

# Trusted Certificates (Certbot)
```shell
./sequenzia certs request
```
Once completed you will have trusted certificates<br/>

You will need to renew your certificates every 90 days using `./sequenzia certs renew`, try to run this command outside of the hours users may be online. It will momentarily restart the server.