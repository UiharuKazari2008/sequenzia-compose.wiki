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

# Optional - Create VPS for Connectivity (Vultr, Cheapest VPS)
1. Create an Account and setup billing
2. On your local host, generate a new setup key
```shell
./sequenzia router keygen-setup
```
3. [Upload your setup public key](https://my.vultr.com/sshkeys/manage/?id=new)
<img width="1660" alt="Screen Shot 2022-10-18 at 20 16 28" src="https://user-images.githubusercontent.com/15165770/196568382-524fe0b8-5621-439c-9997-2d5c679712c8.png">

4. [Deploy a new server](https://my.vultr.com/deploy/)
  * Cloud Compute > Regular Performance 
  * Select the **closest Region near YOU** for best latency
    * If your local area is to expensive look at other close regions
  * Debian Suggested for lowest footprint
  * **AVOID IPv6 ONLY**, Very few if anyone has IPv6 Internet Connectivity let alone will have a connection stable enough to access it
  * Disable Automatic Backups
  * Select the setup you just created
<img width="1275" alt="Screen Shot 2022-10-18 at 20 22 14" src="https://user-images.githubusercontent.com/15165770/196568897-992a8d38-a5ae-4f88-a282-f56d4017d285.png">

<img width="1282" alt="Screen Shot 2022-10-18 at 20 25 53" src="https://user-images.githubusercontent.com/15165770/196569291-eea5203e-079d-4c96-b6dc-08cfe5c706db.png">

<img width="1349" alt="Screen Shot 2022-10-18 at 20 31 49" src="https://user-images.githubusercontent.com/15165770/196569863-837c1e5d-d178-4022-a5d8-9cbf1722aafa.png">

5. Deploy and wait for host to become available and take note of the IPv4 and IPv6 address

<img width="1320" alt="Screen Shot 2022-10-18 at 20 33 32" src="https://user-images.githubusercontent.com/15165770/196570045-b17017eb-4acb-435a-947c-9a3380e7afd5.png">

# Optional - Setup a domain name (Free)
FreeDNS Subdomain names are not owned directly by you and can go offline or unavailable at any time. If you just want you and your friends to access the server this is not a big issue but if your trying to establish a brand then look at NameCheap for a real domain name.

1. [Create a FreeDNS account](https://freedns.afraid.org/signup/?plan=starter)
2. [Go to Registry and find a domain you want to use](https://freedns.afraid.org/domain/registry/)
  * Use the search option to filter the options
  * **Click the domain's name to use it** (See RED arrow)

<img width="1516" alt="Screen Shot 2022-10-18 at 20 38 39" src="https://user-images.githubusercontent.com/15165770/196570702-2b90beb5-1ae4-400d-ba8a-04fbf6d07eb9.png">

3. Enter your subdomain you want (may not be available but try various ones)
4. Enter the **IPv4 Address** in the **Destination** field, then Save

<img width="678" alt="Screen Shot 2022-10-18 at 20 42 36" src="https://user-images.githubusercontent.com/15165770/196571179-6f5bc7fe-3cc2-4bc9-b6ee-a599b4a05845.png">

5. Once, returned to the subdomains page under the domain you are using select Add
6. Change **Type** to **AAAA** and set the **Destination** to the **IPv6 Address**

<img width="624" alt="Screen Shot 2022-10-18 at 20 47 08" src="https://user-images.githubusercontent.com/15165770/196571536-7e4c3a3c-9cef-4e44-86de-fdd902b52f04.png">

7. Take note of the FQDN
  * In this case its `sequenzia-demo.anime-stars.com`

<img width="914" alt="Screen Shot 2022-10-18 at 20 48 19" src="https://user-images.githubusercontent.com/15165770/196571630-238fba6c-2770-4a06-ad72-b5f9dfa69260.png">


# Setup Remote Host
**Skip if you did `Create VPS for Connectivity`**<br/>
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

REMOTE_HOST="sequenzia-demo.anime-stars.com"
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
CONNECT_REMOTE_COMMANDS="ufw allow 80/tcp; ufw allow 443/tcp"
DISCONNECT_REMOTE_COMMANDS="ufw delete allow 80/tcp; ufw delete allow 443/tcp"
DROPPED_REMOTE_COMMANDS=""
```
* Update the `REMOTE_HOST`, `REMOTE_USER`, and `REMOTE_PORT` to your remote host
* **DO NOT MODIFY** `LOCAL_USER`, `LOCAL_PORT`, and `LOCAL_LPORT`
* The default is to use the local proxy web server for HTTPS, If your remote host has as reverse proxy server then use the above line and comment out `FORWARD_PUBLIC`
* `CONNECT_REMOTE_COMMANDS` and `DISCONNECT_REMOTE_COMMANDS` can be commented out if you are not using UFW Firewall
  - You can add commands delimited by `;`
* `CTRL+X`, `Y`, `ENTER` to save and exit

# Configure Sequenzia
```shell
./sequenzia config
```
```json
  "base_url": "https://sequenzia-demo.anime-stars.com/",
  "enable_impersonation": false,
  "use_secure_cookie": true
```
* Replace `sequenzia-demo.anime-stars.com` with your IP/FQDN/Domain Name
* **Set enable_impersonation to false if your server will accessible outside your home network**
  - Failure todo so will allow anyone that knows your public discord ID to login as your account
* `CTRL+X`, `Y`, `ENTER` to save and exit

```shell
./sequenzia env
```
```env
EXTERNAL_FQDN="sequenzia-demo.anime-stars.com"
CERT_EMAIL='SET_EMAIL_HERE@gmail.com'
```
* If you are not using the internal proxy server you can skip this step
* Replace `sequenzia-demo.anime-stars.com` with your IP/FQDN/Domain Name
* Set your email address to request certificates from Certbot
* `CTRL+X`, `Y`, `ENTER` to save and exit

# Discord Redirects
You also need to update the OAuth2 Redirects
* Open [Discord applications](https://ptb.discord.com/developers/applications)
* Select AuthWare
* Go to OAuth2
* In Redirects, Click "Add Another"
* Paste the new URL inside the textbox
  - Same as the base_url and must end with `/discord/callback`

![image](https://user-images.githubusercontent.com/15165770/196573260-01e70250-1aca-4be4-abc2-461e14cfa1bd.png)


# Update and Start
Set the operator mode (append any extra modes), and restart the server
```shell
./sequenzia router keygen-master
./sequenzia mode append router
./sequenzia build
./sequenzia start
./sequenzia logs lantis-router
```
Once started you should see a `Linked!` and a `Accepted publickey for root from 127.0.0.1`, If you have a connection looping and not connecting then you may want to verify the following:
* Is the SSH Port open on the remote host?
* Is there a Firewall on the remote host?
* Did you put the public key in the correct place?

<img width="989" alt="Screen Shot 2022-10-18 at 21 08 08" src="https://user-images.githubusercontent.com/15165770/196573640-06963399-e60a-4e06-be07-758240cfdeb0.png">

# Trusted Certificates (Certbot)
```shell
./sequenzia certs request
```
Once completed you will have trusted certificates<br/>

<img width="985" alt="Screen Shot 2022-10-18 at 21 10 01" src="https://user-images.githubusercontent.com/15165770/196573800-47e32085-ae40-467a-b30c-fbcd342c9395.png">

You will need to renew your certificates every 90 days by running the same command, try to run this command outside of the hours users may be online. It will momentarily restart the server.

You should now be able to login and access your server via its domain name with encryption!

<img width="1718" alt="Screen Shot 2022-10-18 at 21 52 17" src="https://user-images.githubusercontent.com/15165770/196578602-1727a0af-44bd-4fd9-80b5-5694d785633e.png">
