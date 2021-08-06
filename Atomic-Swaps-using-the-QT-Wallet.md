## Contents : 
  * [Requirements](#Requirements)
  * [Explanation Video](#Explanation-Video)
  * [Important to know](#important-to-know)
  * [Supported Address Types](#supported-address-types)
  * [Create a Trade (Offer)](#create-a-trade-offer)
  * [Accept a Trade (Offer)](#accept-a-trade-offer)	
  * [Monitoring and Troubleshooting](Monitoring-and-troubleshooting)
  * [Safety Advisory](#Safety-Advisory)	

 ### Requirements
To follow this tutorial, you will need the following:

Up-to-date MWC QT-Wallet Software: https://github.com/mwcproject/mwc-qt-wallet/releases <br>

 ------

 ### Explanation Video
In addition to this document there is also [a Video explaining the Swap process](https://www.youtube.com/watch?v=qSYP-uq4KX0)<br> Please consider reading through this document first to understand important context about Atomic Swaps.

 ------
### Important to know
 <details open>
  <summary>Here are the most important key Details about Swaps:</summary>
 

<br>Atomic Swaps are a special way to make sure a crosschain peer to peer trade either completes on both sides, or not at all. 
This enables trustless trades between 2 parties without an exchange, but for this to work there are 2 important requirements, 1 relates to "acting in a timely manner" and a second one relates to not setting fee values high enough. 

Due to the nature of Swaps using Multisigs there are technically 2 transactions connected to a trade, the first one "locks" the assets into the multisig. 
The second transaction redeems the locked funds once both parties know required secrets (or in simpler words, the trade was succesfull). 
This second redeem transaction however is required to be mined "in a timely manner" which is set in the Trade Offer initially.


**_What to take away from this paragragh?_**

For a Swap Offer you need to define “Offer Expiration Time”, “Redeem time” and "Number of Confirmations", let's explain those terms and important caviats here.  <br>

1) Make sure to set the Time windows long enough to do required trading steps. (For example 1-3 Days) 

`Offer Expiration Time` needs to be long enough for your peer to accept the offer, send you a message back, and start locking the funds. If you don't specify enough time, your trade will be cancelled automatically and your funds will be locked .   <br>
`Redeem time` needs to be long enough for your transaction to be mined. That might depend on the Transaction fee that you specify. If it takes longer than expected to be mined, that will affect your security because you are not acting in a timely manner.<br>

2) Make sure the security and required fees suit your needs.

`Number of confirmations` need to be large enough so the cost of attack will be higher than your swap amount. The QT wallet calculates what should be a reasonable default value for you; however, you may adjust them as you see fit.

Furhtermore the wallet requests the BTC transaction fee to be included in 2 Blocks from now using www.bitgo.com API's. BTC fees are fluctuating over time, therefore the optimal fee value might be slightly different when the BTC redeem/refund transcation happens. During the trade you can adjust the transaction fee. If you see that your transaction is stuck at the transaction pool, please increase the fee and it will be reposted to the blockchain.
For BCH the fee doesn't need to be adjusted, normally each block includes all transactions from the memory pool.
 
3) Your Wallet needs to be online for certain steps during the Swap process (Indicated by a green bar on the left border of the current step in your "Trade plan").

The Swap can be divided into two phases. First funds get locked and then parties exchange needed secrets (do the swap).

During the first phase, the wallet waits until it gets enough confirmations. If you close the wallet or your wallet is not online such that you miss the timeline (expiration time) your trade will be cancelled and your funds will be refunded when the lock time expires. In this phase your funds are not at risk because no secret has been shared yet. 

During the second stage, you start sharing your secret and an attacker might try to attack you by making you act in a non-timely manner.
The QT wallet does it's best to protect you from possible mistakes. You will not be able to close your wallet if you have any trade that needs to be online. If your PC was restarted or the QT Wallet was closed, please restart it as soon as possible. If you are in a Swap trade make sure to check on it's status from time to time.

 
4) Backup your swap trade data.

Every swap trade uses special secret keys and signatures from another party. As a result, if you lost this data during some hardware failure, you will lose access to your funds which are used in ongoing Swaps. By default the QT wallet forces you to backup your trade data that is needed to refund your trade (this backup doesn’t cover redeem steps). The Trade will be stopped until you successfully saved the trade data. The secondary backup is optional, it doesn't stop the trade and it can be skipped. With the secondary backup you will be able to redeem your funds or get a refund if your peer walks away.
For the backup we recommend using external data storage that will survive possible hardware failure.
</details>

------

 ### Create a Trade offer
  
> **There are some Limitations on what type of addresses can be used for Swaps**, please make sure you use a supported address type from the list below:
#### Supported Address Types
<details open>
  <summary>Supported Address Types for Version 1.2.3 and above</summary>

_**BCH:**_
  - Legacy public key Address, leading symbol is ‘1’ (Multisig not supported!) ([Guide to create Legacy address for Trezor](https://wiki.trezor.io/Bitcoin_Cash_(BCH)))
  - Legacy multisig Address, leading symbol is ‘3’ (Multisig supported)
  - public key bitcoin back Address, started with “bitcoincash:”

_**BTC:**_   (https://en.bitcoin.it/wiki/List_of_address_prefixes)
   - Legacy Address (P2PKH address), Leading symbol is ‘1’ (Multisig not supported!) ([Guide to create Legacy Address for Trezor](https://blog.trezor.io/bitcoin-addresses-and-how-to-use-them-35e7312098ff))
   - Segwit Address (bech32 address), Leading symbol is ‘bc1’ (Multisig supported)
   - Legacy multisig Address (P2SH address), symbol is Leading ‘3’ (Multisig supported)
   - Testnet pubkey hash, leading symbol is ‘m’ or ‘n’

_**LTC:**_   
   - Legacy Address (P2PKH address), Leading symbol is ‘L’ (Multisig not supported!) 
   - Legacy multisig Address (P2SH address), symbol is Leading ‘M’ (Multisig supported)
   - Testnet pubkey hash Address (P2PKH address), leading symbol is ‘m’ or ‘n’
   - Testnet multisig Address (P2SH address), leading symbol is ‘Q’

_**ZCash:**_   
   - Transparent Addresses, Leading symbol is ‘t’ (Multisig not tested!) 

_**Doge:**_   
   - Legacy Address, Leading symbol is ‘D’ (Multisig not tested!)

_**Dash:**_   
   - Legacy Address, Leading symbol is ‘X’
   - Legacy Multisig Address, Leading symbol is ‘X’

</details>

<details>
  <summary>DEPRECATED: Supported Address Types for Version 1.2.1 and above</summary>

_**BCH:**_
  - Legacy public key Address, leading symbol is ‘1’ (Multisig not supported!) ([Guide to create Legacy address for Trezor](https://wiki.trezor.io/Bitcoin_Cash_(BCH)))
  - Legacy multisig Address, leading symbol is ‘3’ (Multisig supported)
  - public key bitcoin back Address, started with “bitcoincash:”


_**BTC:**_   (https://en.bitcoin.it/wiki/List_of_address_prefixes)
   - Legacy Address (P2PKH address), Leading symbol is ‘1’ (Multisig not supported!) ([Guide to create Legacy Address for Trezor](https://blog.trezor.io/bitcoin-addresses-and-how-to-use-them-35e7312098ff))
   - Segwit Address (bech32 address), Leading symbol is ‘bc1’ (Multisig supported)
   - Legacy multisig Address (P2SH address), symbol is Leading ‘3’ (Multisig supported)
   - Testnet pubkey hash, leading symbol is ‘m’ or ‘n’
</details>


<details>
  <summary>DEPRECATED: Supported Address types for Versions older than 1.2.1</summary>
  
_**BCH:**_
  - Legacy public key Address, leading symbol is ‘1’ (Multisig not supported!) ([Guide to create Legacy address for Trezor](https://wiki.trezor.io/Bitcoin_Cash_(BCH)))
  - public key bitcoin back Address, started with “bitcoincash:”


_**BTC:**_   (https://en.bitcoin.it/wiki/List_of_address_prefixes)
   - Legacy Address (P2PKH address), Leading symbol is ‘1’ (Multisig not supported!) ([Guide to create Legacy Address for Trezor](https://blog.trezor.io/bitcoin-addresses-and-how-to-use-them-35e7312098ff))
   - Testnet pubkey hash, leading symbol is ‘m’ or ‘n’
</details>

<br>If you have another party that wants to trade with you, you just need their mwcmqs:// or tor-address in order to send a Proposal. <br>
Both, mwcmqs- and TOR- addresses are shown on the “Receive” page.<br>
Once both parties have agreed upon exchange Rates and locktimes you can create an offer as follows: 

 1.1) Select the Secondary Currency you want to Swap your MWC for<br> 
 1.2) Enter your Bitcoin Address to receive the funds from the Swap. 
 <br>1.3) Enter the mwcmqs:// or .onion tor address into the "Send Offer to..." Field.
 <br>1.4) Click "continue" 
<br><img src="https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Createoffer1.png" width="70%" height="70%">

 2.1) Set an "Offer Expiration time" - the Offer is only Valid for this time-frame.
Please include enough time to start locking the funds in this time-frame.
 <br>2.2) Select the BTC Redeem Time, set this high enough to make sure the BTC Transaction will be mined in time to redeem your funds. (And set a high enough fee) 
<br>2.3) Set a TX Fee to make sure the Transaction is included in a Block by Miners before the BTC Redeem time window is over.
The default fee value is usually reasonable for the current time.
<br>2.4) Click "Review" 

> fees can be adjusted at any moment. If your transaction is stuck at the memory pool, you can increase the fee to decrease the time needed for confirmations.

<br><img src="https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Createoffer2.png" width="70%" height="70%">

The next window (not displayed here) will display the parameters you have chosen for your trade.Please make sure to review all the parameters of the Trade. <br>If you are sure everything is correct and the Fee/Redemtion time is high enough click "Send Offer".

At this point you will need to wait for the Buyer to accept the Trade Offer. Once accepted your Wallet will Lock your MWC Funds automatically and wait for the Buyer to post the BTC collateral. The Wallet will ask you to Backup the Trade to File, if possible save this externally on an USB drive to make sure you have access to those funds in case of catastrophic system failures (such as your hard drive dying).

Once Backed-up you just need to wait for the buyer to post their funds to the lock address. This will look similar to the following Screen: <br>
<img src="https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Createoffer5_waiting.png" width="70%" height="70%">

Once The Buyer has locked their collateral, both parties will need to wait for the specified number of confirmations, after which the wallet will complete the Swap, and redeem the Funds accordingly. <br><br>Congratulations, you swapped your MWC succesfully =) 


------

 ### Accept a Trade offer
  
 1.1)When you receive a new offer, you will be notified via a pop-up dialogue. click on "review" (you can also see received Offers in the swaps window)
<br><img src="https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Receiveoffer1.png" width="50%" height="50%">
 <br>2.1) Make sure the receiver's BTC Address is displayed as receiving address
> If the wallet rejects the address, please ensure that your address conforms to one listed in the [Create a Trade Offer](#create-a-trade-offer) section of this guide. If the address gets rejected you may need to create a new standard legacy BTC wallet in order to receive such an address.

 <br>2.2) Review the Information of the Swap Offer, make sure the Redeem times&Fees are high enough.
<br><img src="https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Receiveoffer2.png" width="60%" height="60%">
 <br>3.1) Make sure to Backup the Trade to ensure access to your funds in case of a Hardware failure.
<br><img src="https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Receiveoffer3.png" width="60%" height="60%">
 <br>4.1) Deposit your Funds into the Multisig Address displayed to you 
<br>![](https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Receiveoffer5.png)
 <br>5.1) Leave the Wallet open and wait for required Confirmations/Locktimes and the Wallet will redeem the MWC automatically to finish the Trade. <br>
<br><img src="https://raw.githubusercontent.com/mwcproject/docs/master/static/img/QT_Swap_Receiveoffer6_waiting.png" width="60%" height="60%">



------

 ### Monitoring and troubleshooting
If there are some errors during the swap trade, the “Swap” icon will start blinking. Please check the status of the Swap for error messages. You might just have a connection problem, please restore your connection if possible.

You can review the history of the Swap at the trade journal, this will also reveal Errors. To view it please double click on the trade row.  Then press the “Trade Details” button. You should have a “trade plan” and a “Trade Journal”. The Trade Plan gives you understanding about the timeline. Most steps have a time limit (expiration time). The Trade Journal allows you to view the main events. If you ever need to ask for help from the dev team, you will need to provide the data located in the Trade Journal in order to troubleshoot the Issue.

------

 ### Safety Advisory
In order to make your trade safe, please follow the timeline and be as decentralized as possible.

 #### Follow the timeline
QT wallet tracks your timeline well, the timing is calculated to ensure that your trade will be safe (attack cost will be higher than your trade amount). You can increase attack cost by increasing the number of confirmations. But a larger number of confirmations will require longer lock time and longer swap time.

 #### Be decentralized.
By default the QT wallet is using a public MWC node and a pair of public electrumX servers. Please keep in mind that any public service are a weak point. Attackers can DDos public services and make them irresponsible. In order to be decentralized we recommend running the embedded MWC node (https://github.com/mwcproject/docs/wiki/Configure-Node-for-QT-Wallet#embedded-node) and your own instance of an ElectrumX server. To ensure your privacy the embedded Node should use TOR connections. Furthermore instances that run over TOR are very hard to locate and attack.

Installing your own ElectrumX server is a bit more complicated, but it highly recommended for large trades  [run your own BTC node and ElectrumX instance](https://freedomnode.com/blog/how-to-install-an-electrum-server-using-full-bitcoin-node-and-electrumx/).

MWC QT wallet has been  tested with 
https://github.com/kyuupichan/electrumx
Branch: altcoin

Also please keep in mind, in order to be able to change the fees for the posted transaction, you will need to modify the ElectrumX API “blockchain.scripthash.listunspent”. That API should not exclude outputs that belong to the transactions at the memory pool. 




