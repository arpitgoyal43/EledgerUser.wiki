### These are all customer APIs in EledgerUser Project:
***

* `POST: http://localhost:8081/customer`

   This POST request is used to create or update the customer.

   **Request Body to create customer:** 

   {
     "borrowId": "string",
     "isDeleted": true,
     "lenderId": "string",
     "name": "string",
     "phone": 0
   }

   **Request Body to update customer:** 

   {
     "borrowId": "string",
     "id": 0,
     "isDeleted": true,
     "lenderId": "string",
     "name": "string",
     "phone": 0
   }

   **Response Body (same for both):**

   {
     "borrowId": "string",
     "id": 0,
     "isDeleted": true,
     "lenderId": "string",
     "name": "string",
     "phone": 0
   }

***

* `DELETE: http://localhost:8081/customer/customer/{id}`

   This POST request is used to create the lender, if the lender details are not preset in database.

   **Request Body for signup API:** 

   Integer: {id}

   **Response Body:**

   true

***
* `GET: http://localhost:8081/customer/lenderId/{lenderId}`

   This GET API is used to get the list of customers using lenderId.

   **Request Parameter:**

   String: {lenderId}

   **Response Body:**

   [
    {
     "borrowId": "string",
     "id": 0,
     "isDeleted": true,
     "lenderId": "string",
     "name": "string",
     "phone": 0
    }
   ]

***
* `GET: http://localhost:8081/customer/customers`

   This GET API is used to get the list of customers from database.

   **Response Body:**
  
   [
     {
        "borrowId": "string",
        "id": 0,
        "isDeleted": true,
        "lenderId": "string",
        "name": "string",
        "phone": 0
   }
   ]

***
* `GET: http://localhost:8081/customer/customer/{id}`

   This GET API is used to get the lender using id from Database.

   **Request Parameter:**

   Integer: {id}

   **Response Body:**

   {
     "borrowId": "string",
     "id": 0,
     "isDeleted": true,
     "lenderId": "string",
     "name": "string",
     "phone": 0
   }
***
* `GET: http://localhost:8081/customer/allcustomers`

   This GET API is used to get the list of all customers including the deleted customer with isDeleted field 'true'. This API is used to keep the record of all customers.

   **Response Body:**

   [
    {
     "borrowId": "string",
     "id": 0,
     "isDeleted": true,
     "lenderId": "string",
     "name": "string",
     "phone": 0
    }
   ]