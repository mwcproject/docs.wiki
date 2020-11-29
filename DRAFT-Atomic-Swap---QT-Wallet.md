**# DRAFT - WIP**


## Contents : 
  * [Requirements](#Requirements)
  * [Important to know](#Restore-and-keep-Chaindata)
  * [Start a Trade (Offer)](#Restore-and-wipe-Chaindata)
  * [Accept a Trade (Offer)](#Restore-and-wipe-Chaindata)	

 ### Requirements
To follow this tutorial, you will need the following:

Up-to-date MWC QT-Wallet Software: https://github.com/mwcproject/mwc-qt-wallet/releases

Before you start, make sure your Software is up to date and to _carefully_ read through needed instructions. 

 ------

 ### Important to know
 

Atomic Swaps are a special way to make sure a crosschain peer to peer trade either completes on both sides, or not at all. 
This enables trustless trades between 2 parties without an exchange, but for this to work there are 2 important requirements, 1 connected to "acting in a timely manner" and a second one connected to not cheaping out on required fees. 

Due to the nature of Swaps using Multisigs there are technically 2 transactions connected to a trade, the first one "locks" the assets into the multisig. 
The second transaction redeems the locked funds once both parties know required secrets (or in simpler words, the trade was succesfull). 
This second redeem transaction however is required to be mined "in a timely manner" which is set in the Trade Offer initially.


**_What to take away from this paragragh?_**

1) Make sure to set the Timewindows long enough to do required trading steps. (For example 1-3 Days) 
If you don't act in a timely manner the trade will be canceled (and you will get your funds back minus some TX fees) 

2) Specify a larger TX fee than you usually would do, as the "redeem transaction" may be mined hours from now, and the TX fees may vary in the future. It is incredibly important that your redeem transaction is included by miners in time to redeem the funds, or they may be at risk! (If not redeemed until after locktime ends you probably loose the locked funds, so make sure the redeem TX will be mined in time) 
 
3) Your Wallet needs to stay online during this process to complete the Swap.

------

 ### Create a Trade offer
  
If you have another party that wants to trade with you, you just need their mwcmqs:// or http:// tor-address in order to send a Proposal. <br>
Once agreed upon exchange Rates and locktimes you can create an offer as follows: 

 1.1) Select the Secondary Currency you want to Swap your MWC for, in this example we use BTC.<br> (Consult the [Supported Secondary Currency List](https://github.com/mwcproject/mwc-wallet/blob/master/doc/atomic_swaps.md#secondary-currency-list) for availlable ones)
 <br>1.2) Enter your Bitcoin Address to receive the funds from the Swap. 
 <br>1.3) Enter the mwcmqs:// or http:// .onion tor address into the "Send Offer to..." Field.
 <br>1.4) Click "continue" 
<br>![](https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Createoffer1.png)

 2.1) Set an "Offer Expiration time" - the Offer is only Valid for this timeframe.
 <br>2.2) Select the BTC Redeem Time, set this high enough to make sure the BTC Transaction will be mined in time to redeem your funds. (And set a high enough fee) 
<br>2.3) Set a high enough TX Fee to make sure the Transaction is included in a Block my Miners before the BTC Redeem time window is over.
<br>2.4) Click "Review" 
<br>![](https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Createoffer2.png)

In the upcoming Window, make sure to review all the parameters of the Trade. <br>If you are sure everything is correct and the Fee/Redemtion time is high enough click "Send Offer" 

Now wait for the Buyer to accept the Trade Offer, once accepted your Wallet will Lock your MWC Funds automatically and wait for the Buyer to post the BTC collateral. The Wallet will ask you to Backup the Trade into a File, if possible safe this externally on an USB drive to make sure you have access to those funds if your harddrive fails.

Once Backed-up you just need to wait for the buyer to post his funds to the lock address. This will look simiar to the following Screen: 
![](https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Createoffer5_waiting.png)

Once The Buyer locked his collateral too you both just need to wait for enough confirmations and the wallet will complete the Swap and redeem the Funds accordingly. <br>Congratulations, you swapped your MWC succesfully =) 


------

 ### Accept a Trade offer
  
 1.1)If you receive a new offer you will get a Pop up informing you, click on "review" (you can also see received Offers in the swaps window)
<br>![](https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Receiveoffer1.png)
 <br>2.1) Make sure the receiver's BTC Address is displayed as receiving address
 <br>2.2) Review the Information of the Swap Offer, make sure the Redeem times&Fees are high enough.
<br>![](https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Receiveoffer2.png)
 <br>3.1) Make sure to Backup the Trade to ensure access to your funds in case of a Hardware failure.
<br>![](https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Receiveoffer3.png)
 <br>4.1) Deposit your Funds into the Multisig Address displayed to you 
<br>![](https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Receiveoffer5.png)
 <br>5.1) Leave the Wallet open and wait for required Confirmations/Locktimes and the Wallet will will redeem the MWC automatically to finish the Trade. <br>
<br>![](https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Receiveoffer6_waiting.png)