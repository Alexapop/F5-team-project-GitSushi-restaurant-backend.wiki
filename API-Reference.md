# Endpoints

- **PRODUCTS** `/api/v1/products`
    - **GET** `/products` - get all products list  → `List<ProductDTOResponse>`
    - **GET** `/products/{id}` - get specific product by `id` → `ProductDTOResponse`
    - **GET** `/products/sushi` - get all products with `cathegody == "sushi"` → `List<ProductDTOResponse>`
    - **GET** `/products/drinks` - get all products with `cathegody == "sushi"` → `List<ProductDTOResponse>`
    - **GET** `/products/desserts` - get all products with `cathegody == "sushi"` → `List<ProductDTOResponse>`
    - **GET** `/products/search?name={param}`  - search products by name (name contains request string) →  `List<ProductDTOResponse>`
    - **POST** `/products` + `ProductDTORequest` - create new product  → `ProductDTOResponse`
    - **PATCH** `/products/{id}`  + `ProductDTORequest`  - update status of product (for admin only) → `ProductDTOResponse`
    - **DELETE** `/products/{id}`  - delete products (admin only) → empty response
- **ORDERS** `/api/v1/orders`
    - **GET** `/orders` - get all orders list → `List<OrderDTOResponse>`
    - **GET** `/orders/{id}` - get specific order by `id`  (user who created this order, admin, cook, deliveryman only) → `OrderDTOResponse`
    - **GET** `/orders/pay/{id}`  - get payment → PDF file of ticket
    - **GET** `/orders/open` - get all orders with `orderStatus != OrderStatus.DELIVERED`  (admin, cook, deliveryman only) → `List<OrderDTOResponse>`
    - **GET** `/orders/unpaid` - get all orders with `paid == false`  (admin, cook, deliveryman only) → `List<OrderDTOResponse>`
    - **POST** `/orders`  + `OrderDTORequest`- create new order  → `OrderDTOResponse`
    - **PATCH** `/orders/{id}` + `{"orderStatus": "INPROGRESS"}` - update spedific status of product (for cook, deliveryman, admin only) → `OrderDTOResponse`
    - **DELETE** `/orders/{id}`  - delete order (admin only) → empty response
- **USERS** `/api/v1/users`
    - **GET** `/users` - get all users list (admin only) → `List<UserDTOResponse>`
    - **GET** `/users/{id}` - get specific user by `id`  (admin only) → `UserDTOResponse`
    - **GET** `/users/customers` - get all users with `userType == UserType.CUSTOMER`  (admin only) → `List<UserDTOResponse>`
    - **GET** `/users/delivery` - get all users with `userType == UserType.DELIVERY`  (admin only) → `List<UserDTOResponse>`
    - **GET** `/users/cooks` - get all users with `userType == UserType.COOK`  (admin only) → `List<UserDTOResponse>`
    - **GET** `/users/admins` - get all users with `userType == UserType.ADMIN`  (admin only) → `List<UserDTOResponse>`
    - **GET** `/users/search?name={param}`  - search products by name (name contains request string) (admin only) →  `List<UserDTOResponse>`
    - **POST** `/users` + `UserDTORequest` -  create new user  → `UserDTOResponse`
    - **PATCH** `/users/{id}`  + `UserDTORequest` - update specific user data (admin and user with that id only) → `UserDTOResponse`
    - **DELETE** `/users/{id}`  - delete user → empty response
- **BILLS** `/api/v1/bills`
    - **GET** `/bills` - get all bills list → `List<BillDTOResponse>`
    - **GET `/bills/pdf`  - get PDF summary → PDF file**
    - **GET `/bills/summary` - get summary JSON data → `SummaryDTOResponse`**
- `/api/v1/auth`
    - ???

- GET /api/v1/summary response example:
    
    ```json
    {
    	"summary": {
    		"total": {
    			"daily": {
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"monthly": 
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"trimestry":
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"yearly": 
    				"orders": 25,
    				"revenue": 200.0
    			} 
    		},
    		"online": {
    			"daily": {
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"monthly": 
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"trimestry":
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"yearly": 
    				"orders": 25,
    				"revenue": 200.0
    			} 
    		},
    		"onsite": {
    			"daily": {
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"monthly": 
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"trimestry":
    				"orders": 25,
    				"revenue": 200.0
    			},
    			"yearly": 
    				"orders": 25,
    				"revenue": 200.0
    			} 
    		}
    	}
    }
    ```