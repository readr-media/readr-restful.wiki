`Subscription` is dedicated to monthly subscription function. it provides functions to record and update subscribe informations, and automates credit card transaction monthly with information users provided. 

# Table of Contents
- [Modularity](#Modularity)
- [Package Layout](#Package-layout)
- [Usage](#Usage)

## Modularity

Subscription depends on Golang interface largely to realize its pluggable modularity. It relies on three domain: database layer, payments package, and invoice package. They all are replaceable.

For the time being, we use MySQL, Tappay, and ezPay as the three services in the back. 

### Dependencies
- Tappay: `/pkg/payment/tappay`
- ezPay: `/pkg/invoice/ezPay`
- MySQL

## Package layout
```.
├── http
│   ├── filter.go
│   ├── handler.go
│   ├── handler_test.go
│   ├── time_parser.go
│   └── time_parser_test.go
├── mysql
│   ├── mysql.go
│   └── mysql_test.go
├── test
│   └── mock
│       └── mock.go
└── subscription.go
 ```

### Domain concerns

`subscription.go` contains the domain types, constants, and interfaces that subsciption depends on. 

The constants, like status of subscription, are declared with Golang's `iota` functionality to achieve **Enum**-like constant groups instead of putting them in `config.json` formerly.

### http


### mysql

### test

------
## Usage

### POST `/subscriptions`

This endpoint provides a handler to add information about a new subscriber. The payload for frontend to attach will looks like this:

```
{
	"member_id": 648,
	"payment_service": "tappay",
	"invoice_service": "ezpay",
	"amount": 100,
	"email": "wonderwoman@wonderwoman.com",
	"created_at": "2019-11-28T00:11:46Z",
	"payment_infos": {
		"prime": "test_3a2fb2b7e892b914a03c95dd4dd5dc7970c908df67a49527c0a648b2bc9",
		"currency": "TWD",
		"details": "show me the money",
		"cardholder": {
			"phone_number": "+886919123467",
			"name": "wonderwomen",
			"email": "wonderwomen@wonderwomen.com"
		}
	},
	"invoice_infos":{
		"item_name": ["訂閱"],
		"item_unit": ["月"],
		"carrier_type":"",
		"carrier_num": "",
		"carrier_title":"",
		"carrier_ubn": "",
		"buyer_name": "ww",
		"item_price": [30],
		"item_count": [1]
	}
}
```


- `member_id`: *(int)* member's id in *READr*
- `amount`(**required**): *(int)* how much we want to get from users?
- `payment_service`: *(string)* which payment service to use in subscription. Default **tappay**
- `invoice_service`: *(string)* which invoice service to use in subscription. Default **ezpay**

#### payment_infos
`payment_infos` records necessary information to finish payment procedure. In the object above is the example for Tappay. the meaning of those fields are as follows:

- `prime`(**required**): the prime token retrieved from Tappay by frontend
- `currency`: default **TWD** by Tappay
- `details`(**required**): description about this transaction

In `cardholder` object, the information will be send to fraud detector. Those fields are required:

- `phone_number`(**required**): phone number of the payer
- `name`(**required**): name of the payer
- `email`(**required**): email of the payer

#### invoice_infos
`invoice_infos` records the necessary information for our invoice service. The example above demonstrate how to do it with ezPay:

- `item_name": ["訂閱"],
- `item_unit": ["月"],
- `carrier_type":"",
- `carrier_num": "",
- `carrier_title":"",
- `carrier_ubn": "",
- `buyer_name": "ww",
- `item_price": [30],
- `item_count": [1]

<!-- TODO: use subscription id seems to be strange -->
### PUT `/subscriptions/{id}`

This endpoint provides the function to modify a single subscription information for a user.

`id`: the subscription id

------
### GET `/subscription/recurring`
