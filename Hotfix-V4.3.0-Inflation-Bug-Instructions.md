# DRAFT VERSION NOT FINAL YET
# Inflation Bug Incident Advisory. 

_Please take your time to read this document carefully._

## Background
In reference to previous announcement: https://forum.mwc.mw/t/critical-bug-report/102

## Backup Data 

IMPORTANT for EXCHANGES: after upgrading, the old chain data will NOT be kept. If you wish to view transactions from the old chain, please back up you old chain data, as well as your old binary.

Before I start to explain the procedure make sure to export your tx history (`mwc-wallet txs > mwc-wallet_TX_History.data`) and to backup whatever data you need to correlate those transactions with your Users, including the old binary. In case your setup relies on data stored by mwc-wallet or mwc-node to correlate users and deposited/withdrawn amounts, it is important that this data is preserved (`wallet_data` and `chain_data` respectively) This ensures that a complete resync from scratch will not affect your ability to analyze this situation after fixing the invalid Chain under any circumstances. 

Validate the Output is complete and then continue. 

## Preamble
There are 2 ways to handle this situation depending on your Setup and preferences, let's elaborate:

### Wait for a Reorg
One Way to handle this Situation is to keep Trading, Deposits, and Withdrawals on hold until the Valid Chain has more Blocks than the exploited one you currently have stored. After that point the Node should switch to the new chain and your wallets should recognize the transactions from the new chain. Once the new chain is recognized, the inflated coins should be invalidated.

In this case, in order to restore trading, deposits and withdrawals you will need to:

1.  Upgrade your Node to Version 4.3.0   
2.  Start the Node and wait for synchronization to finish

### Switch chains manually
The other option would be to force the wallets to switch chains.  

In this case, in order to restore trading, deposits and withdrawals you will need to:

1.  Upgrade your Node to Version 4.3.0   
2.  Start the Node and wait for synchronization to finish

From here on it depends on your Setup, optimally you want to let your wallet just re-scan against the new valid chain without removing it's data first, but this depends on how your system handles the following edge cases;
 
* Some of your System Components may panic if amounts are automatically subtracted if they are all ready spent (Make sure values can be below 0 or ensure they won't get negative)
* Some of your System Components may not rescan/retouch a transaction that was confirmed once with enough confirmations that doesn't exist anymore now on the fixed chain if you manually switch it as there is no Reorg detected. (Make sure your system handles transactions even if not on chain anymore without a reorg event)
* This list may not include every possible edgecase depending on your Setup

If your system can handle above cases you can simply rescan against the fixed chain and the wallet should reflect it's transactions accordingly propagating through your software interaces. 

If your system will not be able to automatically handle confirmed transactions becoming invalid you will need to manually get the data out of your system by comparing the transaction history of the old corrupted chain that you exported and an export of transactions after the resync was finished. 
This will reveal a difference of Transactions that never happened allowing you to act accordingly.
You can then link those Transactions that don't exist anymore to the Accounts that received said transactions, subtracting the resulting data in a manual or an automated manner. If that's the route to go, continue with 4. and 5 and 6.

3.  optimally you want to let your wallet just rescan against the new valid chain without removing it's data first "mwc-wallet scan -d -h 694858 or even a smaller height than 694858"
4. Delete `~/.mwc/main/wallet_data/` (Important backup it before deleting https://github.com/mwcproject/docs/wiki/Hotfix-V4.3.0-Inflation-Bug-Instructions#backup-data)
5.  Restore the same Wallet from Seedphrase, with mwc-wallet init -r command. The seed phrases can be retrieved by mwc-wallet recover before delete the wallet_data folder.
6. Scan the chain to get the owned coins into the new restored wallet, by command mwc-wallet outputs.
7.  export your TX history (`mwc-wallet txs > mwc-wallet_TX_History.data`)

This will get you the needed Data to take actions and to trace missing transactions back to the affected user. 

### Ressources: 
Official Hotfix: https://github.com/mwcproject/mwc-node/releases/tag/4.3.0

Git Patch for Mining Pool Operators and customized Nodes(Please note conflicts, needs some manual interaction): https://cdn.discordapp.com/attachments/554695998585438238/822989244791390218/injection_issue.patch
