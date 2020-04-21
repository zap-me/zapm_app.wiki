# First device

## Merchant Portal Account

### Create an account at the merchant portal

[merchant portal link](http://merchant-zap.herokuapp.com/admin/)

### Enter your bank account details for merchant settlements 

[bank account link](http://merchant-zap.herokuapp.com/admin/BankUser/)

![](https://i.imgur.com/5uAvc36.png)

### Create an **admin** api key

[api key link](http://merchant-zap.herokuapp.com/admin/apikey/)

We create an **admin** api key for our primary device (the one with the recovery words). The primary device can set the wallet address for your merchant portal account, any other secondary mobile devices you have will be configured to use the same account.

![](https://i.imgur.com/UrEX0rM.png)

## Merchant App Installation

Install the merchant app from the app store (iphone) or google play (android)

After the initial installation you will see this screen:

![](https://i.imgur.com/SplUQbk.png)

1. `Create new recovery words`: this is when you create your first ZAP wallet (**IMPORTANT:** always write down your recovery words on paper and keep them safe)

2. `Recover using your recovery words`: this is to use a ZAP wallet you have already created (for example if you are transferring to a new mobile phone)

3. `Recover using raw seed string`: do not use this option

4. `Scan merchant api key`: Use this to attach additional devices to your merchant account (will be explained later)

## Link Merchant App to Merchant Portal

[api key link](http://merchant-zap.herokuapp.com/admin/apikey/)

Go to the api keys section of the merchant portal and click the qrcode icon of the **admin** api key that you created

![](https://i.imgur.com/KOAkxSa.png)

Now in the merchant app go to settings and click the `Scan Api Key` button

![](https://i.imgur.com/nfOmcRb.png)

Your primary merchant app device is now configured.

When you connect your primary device to your merchant portal account it will set the accounts wallet address. You will see the wallet address in the footer of the merchant portal like so:

![](https://i.imgur.com/bVBLy07.png)

# Extra Devices

If you have other devices that you wish to install the merchant app on they will be configured as secondary devices. Secondary devices do not have recovery words, they only have the wallet address of the primary device. Secondary devices cannot send funds from your account, they can only direct customers to send funds into your account.

Before adding secondary devices you **must** have configured a primary device so that the merchant portal account wallet address is set.

## Create a **non** admin api key

[api key link](http://merchant-zap.herokuapp.com/admin/apikey/)

We create an **non** admin api key for any secondary devices. The secondary device can only direct customers to send funds to your primary device wallet account and cannot spend funds.

![](https://i.imgur.com/ypsXCA4.png)

## Merchant App Installation

Install the merchant app from the app store (iphone) or google play (android)

After the initial installation you will see this screen:

![](https://i.imgur.com/SplUQbk.png)

Click the `Scan merchant api key` button

Go to the api keys section of the merchant portal and click the qrcode icon of the **non** admin api key that you created. Scan this api key using the app

Your secondary merchant app device is now configured.