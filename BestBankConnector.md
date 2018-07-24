# BestBankConnector

Connector to the Banco Best API.

## Class

### Constructor

| Parameter   | Type        | Description |
|-------------|-------------|-------------|
| user | User |Object that contain some data of the application.|
| application | Application |Object that contain some data of the application.|

#### Example
Simple Best Bank Connector.



` var app = new Application(appConsumer, appSecret, Environment.Sandbox);`

`var user = new User(accessToken);`
 
`var api = new BestBankConnector(user, app);`


## Method Balance
Gets the user's accounts balance.

#### Syntax

`Balance()`

#### Example

`var balance = api.Balance();`

#### Returns 

List of user accounts with balance

## Method Assets

Gets the user's accounts list with it's permissions.

#### Syntax

`Assets()`

#### Example

`var balance = api.Assets();`

#### Returns 

List of user accounts with permissions of each one.


## Method Moviments

#### Syntax
`Moviments(string accountId)`

Gets the moviment of one specific user's account.

#### Parameters


| Parameter   | Type        | Description |
|-------------|-------------|-------------|
| accountId| string|Internal User's Banco Best Account ID.|


#### Example

`var moviments = api.Moviments("0-G4ECC");`

#### Returns 

List of Moviments.


## Method Transfer



Starts a tranfer requeriment between one specific user's account to another account. The transfer is only complete after the user type the SMS code sent to him.

#### Syntax
` Transfer(string accountId, double amount, string creditorIBAN, string creditorName, string creditorMessage, string debitorMessage)`

#### Parameters


| Parameter   | Type        | Description |
|-------------|-------------|-------------|
| accountId| string|Internal User's Banco Best Account ID|
| amount| double|Money amount|
| creditorIBAN| string|Account's IBAN of who is receiving the transfer|
| creditorName| string|Account's name of who is receiving the transfer|
| creditorMessage| string|A message for who is receiving the transfer|
| debitorMessage| string|A message for who is sending the transfer|


#### Example

`var withdrawRequirement = api.Transfer("0-G4ECC", 10.5, "PT50006500010000000000154", "Creditor Name", "Creditor Message", "Debitor Message");`

#### Returns 

Returns a requirement. The transfer is only confirmed after the user type the SMS code sent to him.