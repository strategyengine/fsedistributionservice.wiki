# Airdrop Types 

1. Full Drop - Drop tokens to any address with a trustline
1. Zero Drop - Drop tokens to any address with a trustline with a zero balance


## Full drop
### Issues
1. Some people setup a significant number of XRP addresses just so they can collect massive amounts of a token during a single airdrop.  They normally push all tokens to a single address after the drop.  Appears automated.

### Remediation
1. No good strategy yet.  Blacklisting individual addresses is in place but manual effort to find addresses.   Need an automated scan of the ledger for bad acting addresses.   

## The zero drop has issues because people move tokens out of their address and end up with a zero balance.
### Issues
1. Address does not have a zero balance because of an exchange purchase of the token.  Then they are skipped by the drop since we see a non-zero balance.
2. Zero balance address receives a drop because they moved coins out after the last drop.   

### Remediation
1. Change the logic to check the last 100k transactions from the sending address.  If that address never sent to an address, consider it eligible.  Do not check the balance anymore.


Yes, YOU can edit this page too!