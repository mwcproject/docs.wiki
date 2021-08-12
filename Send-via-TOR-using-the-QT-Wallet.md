## Contents : 
  * [Requirements](#requirements)
  * [Send via TOR using the QT Wallet](#Send-via-TOR-using-the-GUI-Wallet)
  * [Checking if TOR is online](#Checking-if-TOR-is-online)
------
  
## Requirements
To follow this tutorial, you will need the following:

- Up-to-date MWC QT-Wallet Software: https://github.com/mwcproject/mwc-qt-wallet/releases
- An active Internet Connection
- TOR is running (Runs by default)
------

## Send via TOR using the GUI Wallet

 
 First let's lay out the overall procedure, more detailed instructions with screenshots are below:
 
 1) Select the "Send" Tab
 2) Enter the Amount you wish to send
 3) click on "Next"
 4) Enter the Receiving TOR Address in the "Send to" Field
 5) Click Send  
 6) If you have registered HODL Coins you will see a Dialog to doublecheck the Outputs that are spent.
 If you want to spend those Outputs confirm by clicking "Continue"
 7) Confirm typing your password and wait for the transaction to confirm
 
 
- **Select the "Send" Tab of your Wallet and enter the Amount you want to send:**
  
<details open>
  <summary>Desktop Screenshot</summary>
  <img src="https://github.com/mwcproject/docs/blob/master/static/img/selectsend.png"" width="70%" height="70%">  
  
</details>
<details>
  <summary>Mobile Screenshot (click to expand)</summary>
  <img src="https://github.com/mwcproject/docs/blob/master/static/img/m_selectsend.png" width="35%" height="35%">
  
</details>
  
  <br />
  <br /> 

  
- **Enter the receiving Address and click "Send"**
  
   ![sendtransaction](https://github.com/mwcproject/docs/blob/master/static/img/sendtransaction_tor.png "sendtransaction")  
   
  <br />
  <br /> 

   
- **Confirm by clicking "Continue" and enter your password**
  <br />
  <br /> 

- **To check the current status of the transaction the receiver can go in the _Transaction_ tab. We will need at least to wait 2 min to see it as confirmed.**

  <img src="https://github.com/mwcproject/docs/blob/master/static/img/gui10.png" width="70%" height="70%"> 


  <br /> 
  <br />


- **Once the transaction is confirmed and sent, the recipient needs to wait for enough confirmations to spend the fund received recently.(set to 10 blocks by default) **   

  <img src="https://github.com/mwcproject/docs/blob/master/static/img/gui11.png" width="70%" height="70%"> 


  <br /> 
  <br />


- **Once 10 confirmations (10 minutes) are reached, the recipient received his fund and can spend it directly after**.   

  <img src="https://github.com/mwcproject/docs/blob/master/static/img/gui12.png" width="70%" height="70%"> 

  <br /> 
  <br />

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