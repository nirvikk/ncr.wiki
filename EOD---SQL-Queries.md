## How to run multiple queries at once
### Make sure SQLCMD is turned on SQL Management Studio [Query -> SQLCMD mode]

`:connect 3146SMSSRG002\SQLEXPRESS -U sa -P 7XH2LKkkctEp <br />
update Retail..Selling_RetailTransaction set IsCLosed=1 where RetailTransactionID in (select RetailTransactionId from Retail..Selling_RetailTransaction(nolock)) <br />
GO`

