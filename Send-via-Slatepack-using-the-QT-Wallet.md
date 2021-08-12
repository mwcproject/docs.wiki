## Contents : 
  * [Requirements](#requirements)
  * [Send via Slatepack using the GUI Wallet](#Send-via-File-using-the-GUI-Wallet)
  
------
  
## Requirements
To follow this tutorial, you will need the following:

- Up-to-date MWC QT-Wallet Software : https://github.com/mwcproject/mwc-qt-wallet/releases


------

## Send via File using the GUI Wallet

 
 First let's lay out the overall procedure, more detailed instructions with screenshots are below:
 
 1) Ask the Receiver for his TOR Address
 2) Select the "Send" Tab
 3) Select the "Slatepack" Method
 4) Enter the Amount you wish to send
 5) click on "Next"
 6) Enter a Description if you wish and click "Send" 
 7) Enter the receivers Tor Address (_This step is optional but required for encryption_)
 8) Confirm typing your password and click continue
 9) Exchange your Slatepack content with the recipient 
 10) Receive the Respone Slatepack from your recipient 
 11) Select "Finalize" in the Wallet and click on "Paste Slatepack"
 12) Paste in the Response Slatepack you received and confirm the TX by typing your password
 
 <br />
  <br /> 
 
- **Go to the "Send" Tab of your Wallet, select the Slatepack Method and enter the Amount you want to send:**
  
 <details open>
  <summary>Desktop Screenshot</summary>
  <img src="https://github.com/mwcproject/docs/blob/master/static/img/selectsendslatepack.png" width="70%" height="70%">  
  
</details>
<details>
  <summary>Mobile Screenshot (click to expand)</summary>
  <img src="https://github.com/mwcproject/docs/blob/master/static/img/m_selectsend.png" width="35%" height="35%">
  
</details>
  
  <br />
  <br /> 

  
- **Enter the recipients TOR Address if available and add a Description if you want to, then click "Continue"** (_Recipients TOR-Address is optional but required for encryption of the slatepack_)
  
   ![sendtransactionfile](https://github.com/mwcproject/docs/blob/master/static/img/sendslatepack.png "sendtransactionfile")  
   
   <br />
   <br /> 


- **Exchange your Slatepack with the recipient** (Hint: This can be done via copy paste)
 
  ![createtransfile](https://github.com/mwcproject/docs/blob/master/static/img/copyslatepack.png "Create Transaction File")  
  <br />
  <br /> 


- **Receive the response Slatepack of the Recipient and Finalize the Transaction in the "Finalize" Tab of the Wallet** (Hint: This can be done via copy paste)

 <details open>
  <summary>Desktop Screenshot</summary>
  <img src="https://github.com/mwcproject/docs/blob/master/static/img/finalizeslatepack.png" width="70%" height="70%">  
  
</details>
<details>
  <summary>Mobile Screenshot (click to expand)</summary>
  <img src="https://github.com/mwcproject/docs/blob/master/static/img/m_finalizefile.png" width="35%" height="35%">
  
</details> 
  <br />
  <br /> 
  <br />
 
 
- **To check the current status of the transaction the receiver can go in the _Transaction_ tab. We will need at least to wait 2 min to see it as confirmed.**

![unconfirmed](https://github.com/mwcproject/docs/blob/master/static/img/gui10.png "Unconfirmed")

  <br />
  <br /> 
  <br />


- **Once the transaction is confirmed and sent, the recipient needs to wait for enough confirmations to spend the fund received recently.(set to 10 blocks by default)**   

![confirmed](https://github.com/mwcproject/docs/blob/master/static/img/gui11.png "awaiting confirmations")

  <br />
  <br /> 
  <br />


- **Once 10 confirmations (10 minutes) are reached, the recipient received his fund and can spend it directly after**.   

![+10confirmation](https://github.com/mwcproject/docs/blob/master/static/img/gui12.png "+10 confirmations")



