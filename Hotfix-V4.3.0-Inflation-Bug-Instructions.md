# DRAFT VERSION
## How to handle the Inflation Bug incident. 

_Please take your time to read this document carefully._

One Way to handle this Situation is to keep Trading, Deposits and Withdrawals on hold until the Valid Chain has more Blocks than the exploited one you currently have stored. After that point the Node should switch to the correct chain beeing Reorganized and your wallets should recognise transactions including inflated coins as invalid. 

It's hard to generalize how Exchange's systems work exactly, but if the chain has reorganized the faulty one rescanning transactions that happened after Block 693,000 should reveal some transactions as invalid/non-existent. Hence it should be determinable how many coins were lost by which accounts. 


Before I start to explain the procedure to speed up this process, make sure to export your tx history (`mwc-wallet txs > mwc-wallet_TX_History.data`) and to backup whatever Data you need to correlate those transactions with your Users. In case your setup relies on data stored by mwc-wallet or mwc-node to correlate users and deposited/withdrew amounts it is important that this data is preserved (`wallet_data` and `chain_data` respectively)! This ensures that a complete resync from scratch will not affect your abillity to analyze this Situation after fixing the invalid Chain under any circumstances. 

In order to restore Trading, deposits and withdrawals earlier than a natural Reorg you will need to:
1.  Upgrade your Node to Version 4.3.0
2.  Delete `~/.mwc/main/chain_data/`   
3.  Start the Node and wait for synchronization to finish

From here on it depends on your Setup, optimaly you want to let your wallet just rescan against the new valid chain without removing it's data first, but this depends on how your system handles the following edgecases;
 
* Some of your System Components may panic if amounts are automatically subtracted if they are allready spent (Make sure values can be below 0 or ensure they won't get negative)
* Some of your System Components may not rescan/retouch a transaction that was confirmed once with enough confirmations that doesn't exist anymore now on the fixed chain.(Make sure your system handles detected reorgs correctly and gets notified accordingly)
* This list may not include every possible edgecase depending on your Setup

If your system can handle above Cases you can simply rescan against the fixed chain and the wallet should reflect it's transactions accordingly propagating through your software interaces. 

If your system will not be able to automatically handle confirmed transactions becoming invalid you will need to manually get the data out of your system by comparing the transaction history of the old corrupted chain that you exported and an export of transactions after the resync was finished. 
This will reveal a difference of Transactions that never happened allowing you to act accordingly.
You can then link those Transactions that don't exist anymore to the Accounts that received said transactions, subtracting the resulting data in a manual or an automated manner. If that's the route to go, continue with 4. and 5 and 6.

4.  Delete `~/.mwc/main/wallet_data/
5.  Restore the same Wallet from Seedphrase
6.  export your TX history (`mwc-wallet txs > mwc-wallet_TX_History.data`)

This will get you the needed Data to take actions and to trace missing transactions back to the affected user. 

### Ressources: 
Official Hotfix: https://github.com/mwcproject/mwc-node/releases/tag/4.3.0
Git Patch for Mining Pool Operators and customized Nodes(Please note conflicts, needs some manual interaction): https://cdn.discordapp.com/attachments/554695998585438238/822989244791390218/injection_issue.patch
