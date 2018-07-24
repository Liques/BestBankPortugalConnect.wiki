# AuthorizationFlow

This static class helps to make the painful Auth 2.0 authorization flow faster and easy.

## Class

## <a name="GetBankLoginUrl"></a> Method: GetBankLoginUrl
Gets the user's accounts balance.

#### Syntax

`Uri GetBankLoginUrl(Application application, string redirectUrl, string state = "none", int response_type = 200, string scope = "none")`

### Parameters

| Parameter   | Type        | Description |
|-------------|-------------|-------------|
| application| [Application](Application)|Application representation|
| redirectUrl| string|URL where the user will be redirected after succesful login to the application.|
| state| string (optional)|Custom application variable that will be returned with the 'redirectUrl' as param.|
| response_type| string (optional)|Response Type Code|
| scope| string (optional)|Scope|

#### Example

`AuthorizationFlow.GetBankLoginUrl(myApplication,"http://www.myapplication.com/returnLogin");`

#### Returns 

Login URL at the Banco Best website where the application must redirect the use.

## <a name="GetUserAccessToken"></a>Method: GetUserAccessToken

This is the second step of the authorization flow. Get the User object containing his access token.

#### Syntax

`User GetUserAccessToken(Application application, string temporaryCode, string grand_type = "none")`


### Parameters

| Parameter   | Type        | Description |
|-------------|-------------|-------------|
| application| [Application](Application)|Application representation|
| temporaryCode| string|Parameters returned after the user return to the application.|

#### Example

`var accessToken = AuthorizationFlow.GetUserAccessToken(app, "5f7c768d060a43568779df1b86ffb407");`

#### Returns 

[User object](User) containing his access token and ready to start to make operations.

