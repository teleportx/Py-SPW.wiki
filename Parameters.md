# Class PaymentParams
### attributes
* amount: int - Amount of payment in diamond ore
* redirectUrl: str - URL of page that the user will get to after the payment
* webhookUrl: str - URL where our server will send the request to notify your server about the successful payment
* data: str - A string of up to 100 characters, any useful data can be placed here.
### type conversions
* str - Returns formatted string with attributes

***

# Class TransactionParameters
### attributes
* receiver: str - Number of the card to which the transaction will be made
* amount: int - Transaction amount
* comment: str _(default 'No comment')_ - Transaction's comment

### type conversions
* str - Returns formatted string with attributes
