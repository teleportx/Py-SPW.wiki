# Class SpApi
### Initialization
* card_id: str - String of card ID
* card_token: str - String of card token

## methods
### get_user
**Return class [User](https://github.com/teleport2/Py-SPW/wiki/User#class-user)**

_Getting User_

Parameters:
* discord_id: str - Discord ID of the User
* use_mojang_api: bool - If false then you will not be able to get the user's skin or UUID.

***

### get_users
**Returns list of classes [User](https://github.com/teleport2/Py-SPW/wiki/User#class-user)**

_Getting Users_

Parameters:
* discord_ids: List[str] - List of discord IDs of the users
* delay: float _(default 0.5)_ - The delay between requests _(specified in seconds)_. We recommend setting more if you are going to send a lot of requests
* use_mojang_api: bool - If false then you will not be able to get the user's skin or UUID.

***

### check_access
**Returns bool value of user's access to the server**

_Getting the status of a penetration_

Parameters:
* discord_id: str - Discord ID of the User

***

### check_accesses
**Returns List[bool] values of users's accesses to the server**

_Getting status of penetrations_

Parameters:
* discord_ids: List[str] - List of discord IDs of the users

***

### check_webhook
**Returns bool of webhook validation status**

_Validates the webhook_

Parameters:
* webhook_data: dict - webhook request body
* X_Body_Hash: str - webhook request header X-Body-Hash

***

### create_payment
**Returns str with url to payment page**

_Creating a payment link_

Parameters:
* params: [PaymentParams](https://github.com/teleport2/Py-SPW/wiki/PaymentParams) - payment parameters

***

### create_payments
**Returns list of str with urls to payment pages**

_Creating payment links_

Parameters:
* payments: List[[PaymentParams](https://github.com/teleport2/Py-SPW/wiki/PaymentParams)] - list of classes PaymentParams
* delay: float _(default 0.5)_ - The delay between requests _(specified in seconds)_. We recommend setting more if you are going to send a lot of requests

***

### send_transaction
**Returns None**

_Sending transaction_

Parameters:
* params: [TransactionParameters](https://github.com/teleport2/Py-SPW/wiki/TransactionParameters) - transaction parameters

***

### send_transactions
**Returns None**

_Sending transactions_

Parameters:
* transactions: List[[TransactionParameters](https://github.com/teleport2/Py-SPW/wiki/TransactionParameters)] - list of classes TransactionParameters
* delay: float _(default 0.5)_ - The delay between requests _(specified in seconds)_. We recommend setting more if you are going to send a lot of requests

***

### get_balance
**Returns int with card balance**

_Getting a balance_