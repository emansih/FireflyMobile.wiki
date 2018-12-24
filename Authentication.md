### Open Authentication(OAuth)

1. Login to your Firefly instance
2. Click on `Options`, then `profile`
3. Scroll down to `OAuth Clients` section and click on `Create New Client`
4. Use any name and ensure you are using `http://empty` as your redirect URL. 
<img src="https://github.com/emansih/FireflyMobile/blob/master/art/firefly-web-oauth-dialog.png" height="400" width="1100">

5. Click `Save Changes`
6. Copy the client secret that you have just created
<img src="https://github.com/emansih/FireflyMobile/blob/master/art/firefly-web-oauth-string.png" height="60" width="740">

7. Paste it into the mobile app login screen under `secret` field
<img src="https://github.com/emansih/FireflyMobile/blob/master/art/firefly-mobile-oauth.jpg" height="800" width="400">

---
### Personal Access Tokens(PAT)

1. Scroll down to `Personal Access Tokens`(below `OAuth Clients`)
2. Give it any name, it does not matter. 
3. Click on `create`
4. Copy the content of the text box
5. Paste it into the app