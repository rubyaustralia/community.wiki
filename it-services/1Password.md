## 1Password

1Password is used as our password manager. 

It is on an Early Adopter Business Plan. 

It currently contains 15 vaults related to the different teams. 

1Password has 2 types of accounts. 

* Paid Accounts - required to access to multiple vaults.
  * A Paid account should never be added to a vault, it should only be added to a role/group, which includes access to a vault. 
* Guest Accounts - access to a single vault. 
  * A Guest account cannot be added to a role/group so should be added to a single vault. 
  * If a guest account is being elevated to a paid account, it should be removed as a direct member from it's existing vault.
