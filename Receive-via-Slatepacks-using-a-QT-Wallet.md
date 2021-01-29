
## Contents : 
  * [Requirements](#requirements)
  * [Receive via Slatepacks using a QT Wallet](#receive-via-Slatepacks-using-a-QT-wallet)
  
## Requirements
To follow this tutorial, you will need the following:
- Up-to-date MWC QT-Wallet Software: https://github.com/mwcproject/mwc-qt-wallet/releases


------

## Receive via Slatepacks using a GUI MWC Wallet

 
 First let's lay out the overall procedure, more detailed instructions with screenshots are below:
 
 1) Receive the Slatepack and generate a respone. (This can be done by a copy paste, or is received via TOR directly if you are online)
 2) Generate a Slatepack respone and Exchange it with the sender (This can be done by a copy paste, or is received via TOR directly if the Sender is online)
 3) Wait for the Transaction to confirm
 
  
  <br />
  <br /> 
  
- **If you received a Slatepack simply click on the "Receive MWC by Slatepack" Button in the "receive" Tab of the Wallet and paste the Slatepack you received**
  
  ![receivefileqt](https://github.com/mwcproject/docs/blob/master/static/img/receiveslatepackq.png "Receive Transaction File")  
  
  <br />
  <br /> 
  <br /> 
  
- **Click on Continue and then on "Generate Response" and confirm by typing your password**
<br>
   
- **Copy and paste the Response Slatepack back to the exchange or Sender and wait for the Transaction to confirm.**
  
  ![generateredsponse](https://github.com/mwcproject/docs/blob/master/static/img/generateresponseslatepack.png "Generate Response")
  
  <br />
  <br /> 
  <br /> 
  


- **To check the current status of the transaction go in the _Transaction_ tab. As we saw before the transaction still has no confirmations yet, you will need at least to wait 2 min to see it as confirmed.**

![unconfirmed](https://github.com/mwcproject/docs/blob/master/static/img/gui10.png "Unconfirmed")

  <br />
  <br /> 
  <br />


- **Once the transaction is confirmed you need to wait for enough confirmations (set to 10 blocks by default) to spend the fund received recently.**   

![confirmed](https://github.com/mwcproject/docs/blob/master/static/img/gui11.png "awaiting confirmations")

  <br />
  <br /> 
  <br />


- **Once 10 confirmations (10 minutes) are reached, you can spend it directly after**.   

![+10confirmation](https://github.com/mwcproject/docs/blob/master/static/img/gui12.png "+10 confirmations")



