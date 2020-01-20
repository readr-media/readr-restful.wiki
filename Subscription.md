`Subscription` is dedicated to monthly subscription function. It provides functions to record information about subscribers, and will .
it largely integrated with internal service implementation about payment and invoice.

# Table of Contents
- [Modularity](#Modularity)

## Modularity
------
Subscription depends on Golang interface largely to realize its pluggable modularity. It relies on three domain: database layer, payments package, and invoice package. They all are replaceable.

For the time being, we use MySQL, Tappay, and ezPay as the three services in the back. 

### Dependencies
- Tappay: `/pkg/payment/tappay`
- ezPay: `/pkg/invoice/ezPay`
- MySQL

### Package layout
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

