https://github.com/mwcproject/docs/wiki/Restore-QT-Wallet-from-Seedphrase/_edit

## Contents : 
  * [Preamble](#preamble)
  * [Restore and keep Chaindata](#Restore-and-keep-Chaindata)
  * [Restore and wipe Chaindata](#Restore-and-wipe-Chaindata)
	
## Preamble
Before you start, make sure your Software is up to date!

Some errors might require you to restore your Wallet from Seedphrase.
If you have a transaction Error and can't seem to resolve it, restoring from Seed is the way to go!

First, try to keep Chaindata intact to preserve your transactionhistory.
If the Error persists, Go for the second Option and Wipe Chaindata too!

 
 ### Restore and keep Chaindata 
 
 1) [How to Restore a Instance by Seed](https://github.com/mwcproject/docs/wiki/Managing-Instances-in-the-QT-Wallet/#how-to-restore-a-instance-by-seed)
 
 Usually this does the trick, in Case the Error persists try to wipe Chaindata as shown below.
 
 
------

 ### Restore and Wipe Chaindata 
  
   **Make sure your QT Wallet is stopped for this**
   
 1) Delete the Chaindata Directory (Folders/Commands listed below)
 2) [How to Restore a Instance by Seed](https://github.com/mwcproject/docs/wiki/Managing-Instances-in-the-QT-Wallet/#how-to-restore-a-instance-by-seed)
 

 **How to remove the Chaindata Folder:** 
 
 #### Linux

 `rm -rf ~/.mwc/main/chain_data`

 #### Windows
 
 `rmdir /S /Q C:\Users\%username%\.mwc\main\chain_data`

 Make sure your Node is Synced completely before further actions you can see this by a green Circle in the bottom right "Mainnet" Button.
 


