## Contents : 
  * [Requirements](#requirements)
  * [Installing TOR](#Installing-TOR)
  * [Receive via TOR using the CLI Wallet](#receive-via-tor-on-mwc-wallet)
  
## Requirements
To follow this tutorial, you will need the following:
- Up-to-date MWC CLI-Wallet Software: https://github.com/mwcproject/mwc-wallet/releases
- Up-to-date mwc-node Software: https://github.com/mwcproject/mwc-node/releases
- An active Internet Connection
- Up-to-date [TOR](https://www.torproject.org/download/) Browser Installation
- An existing initialized CLI Wallet [(See CLI Doc here)](Wallet-User-Guide#init)
------
## Installing TOR

To use TOR with the CLI Wallet we need to install TOR first. 

The Installation depends on your OS, you can use the following command on **linux**:

`sudo apt install tor`

Or the following on **macos**:

`brew install tor`

On **Windows** you will need to Download and execute the Setup of [TOR](https://www.torproject.org/download/).

  > **Important:** This should make Tor available to the CLI-Wallet via the %path% Variable, on Windows you might need to manually set it tho, see [How to do that here!](https://github.com/mwcproject/docs/wiki/Troubleshooting-TOR#unable-to-start-tor-listener-check-that-tor-is-installed-and-on-your-path-cliwindows-only)

------
## Receive via TOR on mwc-wallet

 First let's lay out the overall procedure, more detailed instructions with screenshots are below:
 
 1) Start your Node and **wait for it to Sync**
 2) Open a Commandline or Shell and navigate to your Wallet's Folder
 3) Set your wallet to listen
 4) Confirm typing your password
  
  
- **Start your Node and make sure it is fully synchronised before continuing!**
  
  ![nodesynced](https://github.com/mwcproject/docs/blob/master/static/img/nodesynced.png "Node Fully Synced")  
  
  <br />
  
- **Open a Commandline or shell in your Walletfolder and then execute the following command:** 
  > Let this terminal open and running during the whole withdrawal process
   
    `mwc-wallet listen`<br>
    `<enter password>`
       
  ![mwc-wallet](https://github.com/mwcproject/docs/blob/master/static/img/check_listeners_cli_1.png "run mwc-wallet")  
  
  <br />

 - You can now receive transactions over TOR. 
  > Note that a typical TOR address is similar to: `http://amitymlh12345clypgvjgc2scaxvqf1234lokxtujvswtqnb74rnyd.onion` you can see yours in the listening wallet terminal <br>_(The CLI might only display the "inner" part without `http://` or `.onion`)_
  
  <br /> 
   
   - Once the payement is received you will see a corresponding Output in the listening Wallet Terminal
![receivednotification_cliTor](https://github.com/mwcproject/docs/blob/master/static/img/receivednotification_cliTor.png "unconfirmed")
 
  > Note that the transaction is still ```UNCONFIRMED``` and it's in ```AWAITING FINALIZATION``` - you can check the status by executing `mwc-wallet info` 
   