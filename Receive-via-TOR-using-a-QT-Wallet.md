## Contents : 
  * [Requirements](#requirements)
  * [Receive via TOR using a QT Wallet](#Receive-via-TOR-using-a-QT-Wallet)
  * [Checking if TOR is online](#Checking-if-TOR-is-online)

## Requirements
To follow this tutorial, you will need the following:
- Up-to-date MWC QT-Wallet Software: https://github.com/mwcproject/mwc-qt-wallet/releases
- An active Internet Connection
- TOR is running (Runs by default)

------

## Receive via TOR using a QT Wallet

 
 First let's lay out the overall procedure, more detailed instructions with screenshots are below:
 
 1) Request the Payment to your TOR address (you can find it in the Receive Tab)
 2) Dont close the wallet until the payment was received
 


- Once the payement is sent, you will have a pop-up confirming that you received a payement, but at this step **the transaction still ```UNCONFIRMED``` and it's in ```AWAITING CONFIRMATION``` as you can see below :**

![popupreceived](https://github.com/mwcproject/docs/blob/master/static/img/receivednotification.png "Received transaction")


  <br />
  <br /> 
  <br />


- **To check the current status of the transaction go in the _Transaction_ tab. As we saw before the transaction still have no confirmation yet, you will need at least to wait 2 min to see it as confirmed.**

![unconfirmed](https://github.com/mwcproject/docs/blob/master/static/img/gui10.png "Unconfirmed")

  <br />
  <br /> 
  <br />


- **Once the transaction is confirmed and so received, the recipient needs to wait enough confirmations (set to 10 blocks by default) to spend the fund received recently.**   

![confirmed](https://github.com/mwcproject/docs/blob/master/static/img/gui11.png "awaiting confirmations")

  <br />
  <br /> 
  <br />


- **Once 10 confirmations (10 minutes) are reached, the recipient received his fund and can spend it directly after**.   

![+10confirmation](https://github.com/mwcproject/docs/blob/master/static/img/gui12.png "+10 confirmations")



## Checking if TOR is online

If TOR is listed in the Status Bar on the Bottom (2) TOR is online:

   ![settings](https://github.com/mwcproject/docs/blob/master/static/img/check_listeners_1.png "Listener Page")  

You can also manually Check in the Listeners page by doing the following:

1) Start and unlock your wallet

2) Enter the Listener Settings by clicking the Gear Icon and selecting "Listeners"

   ![settings](https://github.com/mwcproject/docs/blob/master/static/img/gui2.png "Listener Page")  

3) Verify that the Status of TOR is "Online"

   ![settings](https://github.com/mwcproject/docs/blob/master/static/img/check_listeners_1.png "Listener Page")  

If TOR is not Online check https://github.com/mwcproject/docs/wiki/Troubleshooting-TOR for known Issues/causes
