Enhanced Security Mode (ESM) allows you to protect your Sequenzia instance and gain insights into the authentication activity of end users. ESM is not designed to be a full mitigation system nor will it be able to do that, It's designed to mainly stop the main majority of dumb user things like VPNs and Key sharing.

## Enable ESM
ESM is enabled by default as of Sequenzia v20.2, new installations may have it disabled per the installation instructions. To enable ESM remove the `disable_esm` line from your config.json

## What triggers a ESM Failure
There are hard faults and soft faults, hard faults will stop a login while soft faults will require a session to re-authenticate (silently or require login if that fails or has expired)<br/>

**Hard Faults**
* No Geo Location Information
  * VPN Address
  * Hosted Address Space
  * Blocked ASN
  * Blocked Counties
* No User Agent or Blocked User Agent
* Unrecognized Browser
* IP Address Jumping (Disabled by default)

**Soft Faults**
* ESM Key Failure
* IP Address Changes

## ESM Configuration
Use the following options to disable or filter user authentication. Be default all protections are enabled and you must disable them if needed.

### Lockout user on ESM tripwire
This option will lock a users account when a ESM failure is triggered. This will require a administrator to unlock the account manually after an investigation has been completed. This is disable by default and is considered a high security option.
```json
  "esm_lockout": true
```

### Wipe user tokens on ESM tripwire
This option will erase all users tokens when a ESM failure is triggered. This will prevent any silent logins, de-validate all stored sessions and cookies, disable static key login. This is disable by default and is considered an extreme security option.<br/>
**Warning: You may make some people mad, at this time ESM is alpha and can be tripped easily.**
```json
  "esm_lockout_wipe_keys": true
```

### De-Authenticate on ESM Key failure (iP Address change)
This option will kick/de-authenticate a users session if the IP Address changes or the ESM Key is broken.<br/>
This will result in a user having to login again via Discord, This option is not recommend due to uses switching from Wi-Fi to Mobile. (Later update will enable you to allow transition to mobile IP addresses)
_ESM Key's are based on a users `hash(ID + Session + IP Address)`_
```json
  "esm_kick_on_jump" : true
```

### Don't Re-Authenticate on ESM Key Failure
Same as above but by default if a ESM key is broken it will start a silent re-authentication and generate a new key. If disabled there will be no new key and the original key will be used but will mismatch. The new key will only be regenerated at the next silent login
```json
  "esm_no_verify_jumpping": true
```

### Disable Location Identification Requirement
This option will disable the requirement that a client IP can be attached to a geo location, otherwise the session is dropped and a ESM alert is triggered.<br/>
If you disable this option this will also disable:
* User Agent Requirement
* No VPN
* No Hosting (Digital Ocean, etc.)
* Block ASN
* Block Counties

```json
  "esm_no_geo": true
```

### Bypass IP Subnets
This option will bypass ESM Geo requirements for a IP subnet, This option is useful to allow access via your local network but should be disabled if you have no private IP address space or are hosted in a cloud.
```json
  "esm_allow_ip": [
    "192.168.0."
  ]
```

### Allow VPN
This option will allow users to authenticate via a VPN
```json
  "esm_geo_allow_vpn": true
```

### Disable CloudFlare WARP
This option will disable users from connecting via CloudFlare WARP (or Apple's Limit IP Address Tracking). This is allowed by default because WARP provides a round about location that can still be used to block counties while not providing exact long lat.<br/>
**It should also not be expect that most end users will have a idea of how to disable this on iOS or will remember to do so.**
```json
  "esm_geo_disable_warp": true
```

### Allow Hosting
This option will allow authentication via IP Address space that is identified as a "hosting provider" or cloud service, This can help to prevent crawling
```json
  "esm_geo_allow_hosted" : true
```

### Block ASNs
This options will allow you to block ASNs that are not caught by the above or you do not want to allow in general
```json
  "esm_geo_blocked_asn" : [
    "GOOGLE INC."
  ]
```

### Block Counties
This options will allow you to block specific counties that should not be allows to authenticate
```json
  "esm_geo_blocked_country" : [
    "japan"
  ]
```

### Subscribe to the community sourced ASN blacklist
There will be a community sources ASN blacklist that can be installed and used at a later date, Please standby