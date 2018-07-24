# BestBankConnector

Connector to the Banco Best API.

## Class

### Constructor

| Parameter   | Type        | Description |
|-------------|-------------|-------------|
| user | [User](User) |Object that contain some data of the application.|
| application | [Application](Application) |Object that contain some data of the application.|

#### Example
Simple Best Bank Connector.



` var app = new [Application](Application)(appConsumer, appSecret, Environment.Sandbox);`

`var user = new [User](User)(accessToken);`
 
`var api = new BestBankConnector(user, app);`


##<a name="balance"></a> Method Balance
Gets the user's accounts balance.

#### Syntax

`Balance()`

#### Example

`var balance = api.Balance();`

#### Returns 

List of user accounts with balance

## <a name="assets"></a>Method Assets

Gets the user's accounts list with it's permissions.

#### Syntax

`Assets()`

#### Example

`var balance = api.Assets();`

#### Returns 

List of user accounts with permissions of each one.


## <a name="moviments"></a>Method Moviments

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


## <a name="transfer"></a>Method Transfer



Starts a tranfer requeriment between one specific user's account to another account. The transfer is only complete after the user type the SMS code sent to him.

#### Syntax
`OperationRequirement Transfer(string accountId, double amount, string creditorIBAN, string creditorName, string creditorMessage, string debitorMessage)`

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



## <a name="pay"></a>Method Pay



Starts a portuguese payment bill requeriment between one specific user's account to another account. The payment is only complete after the user type the SMS code sent to him.

#### Syntax
` OperationRequirement Pay(string accountId, double amount, string entity, string reference, string creditorMessage, string debitorMessage)`

#### Parameters


| Parameter   | Type        | Description |
|-------------|-------------|-------------|
| accountId| string|Internal User's Banco Best Account ID|
| amount| double|Money amount|
| entity| string|Entity number of the bill|
| reference| string|Reference number of the bill|
| creditorMessage| string|A message for who is receiving the transfer|
| debitorMessage| string|A message for who is sending the transfer|


#### Example

`var withdrawRequirement = api.Pay("0-G4ECC", 66, "5478", "123668755", "Creditor Message", "Debitor Message");`

#### Returns 

Returns a requirement. The payment is only confirmed after the user type the SMS code sent to him.



## <a name="confirmoperation"></a>Method ConfirmOperation



It confirms and completes a tranfer or a payment.

#### Syntax
` bool ConfirmOperation(string accountId, string smsCode, string paymentCode)`

#### Parameters


| Parameter   | Type        | Description |
|-------------|-------------|-------------|
| accountId| string|Internal User's Banco Best Account ID|
| smsCode| double|SMS Code sent to the user. In Sandbox, the only value is '1234'.|
| paymentCode| string|Payment Code sent previously when the transfer requirement or the payment requirement is complete.|


#### Example

`var withdrawRequirement = api.Pay("0-G4ECC", 66, "5478", "123668755", "Creditor Message", "Debitor Message");`

`var smsCode = Console.ReadLine(); // Wait the user answer the code sent via SMS. In sandbox environment the only value is "1234".`

`var isPaid = api.ConfirmOperation("0-G4ECC", smsCode, withdrawRequirement.PaymentCode);`


#### Returns 

Confirms is the tranfer or payment was completed.