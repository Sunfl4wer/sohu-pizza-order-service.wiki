# API
`/pizza/orders`
* Method: POST
* Required JSON body consists of:
````javascript
{
    "userInfo":
    {
        "name" : name of the user, // *REQUIRED*
        "email" : email of the user, // *REQUIRED*
        "phoneNumber" : phone number of the user, // *REQUIRED*
        "address" : street address, // *REQUIRED*
        "method": paymen method, // *REQUIRED*
        "cardNumber": credit card number, // *REQUIRED IF PAYMENT METHOD IS "Credit card"*
        "nameOnCard": name on card, // *REQUIRED IF PAYMENT METHOD IS "Credit card"*
        "expire": expiration date, // *REQUIRED IF PAYMENT METHOD IS "Credit card"*
        "security": security code // *REQUIRED IF PAYMENT METHOD IS "Credit card"*
    },
    "cartInfo": information for the products in cart
````
1. Credit Card
````javascript
{
    "userInfo":
    {
        "name" : "Son Nguyen",
        "email" : "sunfl4wer@gmail.com",
        "phoneNumber" : "0389875270",
        "address" : "68/54 Dong Nai, p 13, q 10, tp HCM",
        "method": "creditCard",
        "cardNumber": "123456",
        "nameOnCard": "Sohu Pa",
        "expire": "07/2020",
        "security": "123456"
    },
    "cartInfo":
    	[
		   {
		      "id" : "5eb532edc9cb6804f57f9037",
		      "name" : "Fries",
		      "imageURL" : "/images/SideDish/fries.jpg",
		      "pricing" : 40000,
		      "category" : "SIDE_DISH",
		      "quantity" : 1
		   },
		   {
		      "id":"5eb532edc9cb6804f57f9030",
		      "name":"BBQ Chicken Pizza",
		      "imageURL":"/images/Pizza/bbq_chicken_pizza.jpg",
		      "pricing":{
		         "size":[
		            "SMALL",
		            "MEDIUM",
		            "LARGE"
		         ],
		         "price":[
		            99000,
		            199000,
		            299000
		         ],
		         "selected":1
		      },
		      "additionalOption":{
		    	"option":[
					"NONE",
				    "EXTRA_CHEESE"
				],
				"price":[
					0,
				    30000
				],
				"selected":0
			   },
			  "category":"PIZZA",
			  "quantity":1
			}
		]
}
````
2. COD
````javascript
{
    "userInfo":
    {
        "name" : "Son Nguyen",
        "email" : "sunfl4wer@gmail.com",
        "phoneNumber" : "0389875270",
        "address" : "68/54 Dong Nai, p 13, q 10, tp HCM",
        "method": "COD",
        "cardNumber": "",
        "nameOnCard": "",
        "expire": "",
        "security": ""
    },
    "cartInfo":
    	[
		   {
		      "id" : "5eb532edc9cb6804f57f9037",
		      "name" : "Fries",
		      "imageURL" : "/images/SideDish/fries.jpg",
		      "pricing" : 40000,
		      "category" : "SIDE_DISH",
		      "quantity" : 1
		   },
		   {
		      "id":"5eb532edc9cb6804f57f9030",
		      "name":"BBQ Chicken Pizza",
		      "imageURL":"/images/Pizza/bbq_chicken_pizza.jpg",
		      "pricing":{
		         "size":[
		            "SMALL",
		            "MEDIUM",
		            "LARGE"
		         ],
		         "price":[
		            99000,
		            199000,
		            299000
		         ],
		         "selected":1
		      },
		      "additionalOption":{
		    	"option":[
					"NONE",
				    "EXTRA_CHEESE"
				],
				"price":[
					0,
				    30000
				],
				"selected":0
			   },
			  "category":"PIZZA",
			  "quantity":1
			}
		]
}
````
# Contract
## Success Response
* Return HTTP 201 (OK)
* Set the Content-Type, request in the header
* Data with content: "Order Created Successfully!"
* Links with "self" relation
### Example
````javascript
{
    "code": 201,
    "data": "Order Created Successfully!",
    "links": {
        "links": [
            {
                "href": "http://sohu-pizza-order-service.herokuapp.com/pizza/orders",
                "relation": "Self",
                "method": "POST"
            }
        ]
    }
}
````
## Exception Response
1. Wrong credit card information
* Return HTTP 401 (UNAUTHORIZED)
* Set the Content-Type, request in the header
* Data with error response body
* Links with "self" relation
### Example
````javascript
{
    "code": 401,
    "data": {
        "errors": {
            "timestamp": "2020-05-11T12:53:06.895",
            "status": "UNAUTHORIZED",
            "code": 401,
            "message": "Request body is invalid.",
            "reason": "Bad field values.",
            "where": {
                "cardNumber": "123456",
                "nameOnCard": "Sohu Pa",
                "expire": "07/2020",
                "security": "123456"
            },
            "when": {
                "validation": "Invalid!"
            }
        }
    },
    "links": {
        "links": [
            {
                "href": "http://sohu-pizza-order-service.herokuapp.com/pizza/orders",
                "relation": "Self",
                "method": "POST"
            }
        ]
    }
}
````