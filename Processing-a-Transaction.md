## How to process a Transaction
### Things need to know
- Blocks in the chain may receive many transactions and the blockchain might be very, very long, it could take eons to process a new transaction because we have to find and check its inputs.
- To get around this one can use an extra collection of all unspent transactions that can be used as inputs in **main Blockchain class** e.g - 
```public static HashMap<String,TransactionOutputs> global_UTXOs = new HashMap<String,TransactionOutputs>(); //list of all unspent transactions. ```
### Steps to Process a transaction
1) verify the signature. if false return else step 2
2) collect the unspent TO of sender from **global_UTXOs** using the TO id from TI and add those global TO in TI's corresponding TO.
3) check whether sender have the money he wants to send.[sum of total value of TO.value > minimum transaction] if have money then continue transaction.
4) now subtract the sent money as a leftover money, create transaction id and create two new TO and add it to the global_UTXO's list.
Two transaction will be like that....
One) new TransactionOutput( this.reciepient, value,transactionId) // for receiver
Two) new TransactionOutput( this.sender, leftover,transactionId)
5) now remove sender's previous transaction history from global_UTXO's list.
DONE.