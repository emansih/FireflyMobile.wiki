See this [page](https://github.com/emansih/FireflyMobile/wiki/Self-Signed-Cert) if you are using a self signed cert. 

### Open Authentication(OAuth)

1. Login to your Firefly instance
2. Click on `Options`, then `profile`
3. Scroll down to `OAuth Clients` section and click on `Create New Client`
4. Use any name and ensure you are using `http://empty` as your redirect URL. 
<img src="https://github.com/emansih/FireflyMobile/blob/master/art/firefly-web-oauth-dialog.png" height="200" width="400">

5. Click `Save Changes`
6. Copy the client secret that you have just created
<img src="https://github.com/emansih/FireflyMobile/blob/master/art/firefly-web-oauth-string.png" height="60" width="740">

7. Paste it into the mobile app login screen under `secret` field
<img src="https://github.com/emansih/FireflyMobile/blob/master/art/firefly-mobile-oauth.jpg" height="400" width="200">

Click sign in and you will be bought to your Firefly III instance. Complete the sign in process.

#### Chromium Browsers

For Chromium based browsers, you will be redirected back to the app once authentication is successful. 


#### Firefox Browsers

For Firefox and it's derivatives(Fennec / Firefox focus), there is an extra step. Once authentication is completed, you will be shown a `Server not found` error message. Click on refresh and then click on the Android icon in the address bar, you will be redirected back to the app.

<img src="https://user-images.githubusercontent.com/5896415/50226682-cd177380-03de-11e9-80c3-0ce4d6079046.png" height="400" width="200">


#### FOSS Browser

For [FOSS Browser](https://github.com/scoute-dich/browser), the steps are somewhat similar to Firefox. 

1. Click on the notification that pops up

<img src="https://raw.githubusercontent.com/wiki/emansih/FireflyMobile/images/fossbrowser_notification.jpg" height="400" width="200">

2. You will be shown a `ERR_NAME_NOT_RESOLVED` error message. Click on the overflow menu button

<img src="https://raw.githubusercontent.com/wiki/emansih/FireflyMobile/images/fossbrowser_page_not_found.jpg" height="400" width="200">


3. Click on share button and `Open link with ...`
<img src="https://raw.githubusercontent.com/wiki/emansih/FireflyMobile/images/fossbrowser_openwith.jpg" height="400" width="200">


---
### Personal Access Tokens(PAT)

1. Scroll down to `Personal Access Tokens`(below `OAuth Clients`)
2. Give it any name, it does not matter. 
3. Click on `create`
4. Copy the content of the text box
<img src="https://github.com/emansih/FireflyMobile/blob/master/art/firefly-web-pat-dialog.png" height="400" width="400">

5. Paste it into the app
<img src="https://github.com/emansih/FireflyMobile/blob/master/art/firefly-mobile-pat.jpg" height="400" width="200">
