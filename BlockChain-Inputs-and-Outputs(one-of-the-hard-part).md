## Transaction Inputs(TI)
### What things TI holds for
- a Transaction Output Id
- a Transaction Output object
### Things need to know
- To own 1 bitcoin, one has to receive 1 Bitcoin. The ledger doesn’t really add one bitcoin to you and minus one bitcoin from the sender.
- The sender **referenced** that he/she previously received one bitcoin, then a transaction output was created showing that 1 Bitcoin was sent to your address.
- **Transaction Output Id** holds the address of a users previously **received** coin/transactions output id
- Calculating all TI's output objects value[sum(TI.TO.value)] we can find the current balance of that definite user. 
## Transaction Outputs(TO)
### What things TO holds for
- a Output Id
- a recipient Public key(In case of sender it encapsulates receiver's public key and in case of receiver it encapsulates own public key means new owner's key will set here)
- value (amount of the coin he owns)
- parent Transaction Id (the id of the transaction when a transaction happen)
