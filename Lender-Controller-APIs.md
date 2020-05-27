### These are all lender APIs in EledgerUser Project:
***

* `POST: http://localhost:8081/lender`

   This POST request is used to create or update the lender.

   **Request Body to create lender:** 

   {
     "email": "string",
     "lenderId": "string",
     "name": "string",
     "password": "string",
     "phone": 0,
     "shopName": "string"
   }

   **Request Body to updatelender:** 

   {
     "email": "string",
     "id": 0,
     "lenderId": "string",
     "name": "string",
     "password": "string",
     "phone": 0,
     "shopName": "string"
   }

   **Response Body (same for both):**

   {
     "email": "string",
     "id": 0,
     "lenderId": "string",
     "name": "string",
     "password": "string",
     "phone": 0,
     "shopName": "string"
   }


***

* `POST: http://localhost:8081/lender/signup`

   This POST request is used to create the lender, if the lender details are not preset in database.

   **Request Body for signup API:** 

   {
     "email": "string",
     "lenderId": "string",
     "name": "string",
     "password": "string",
     "phone": 0,
     "shopName": "string"
   }

   **Response Body:**

   {
     "email": "string",
     "id": 0,
     "lenderId": "string",
     "name": "string",
     "password": "string",
     "phone": 0,
     "shopName": "string"
   }

***
* `GET: http://localhost:8081/lender/lenderId/[lenderId}`

   This GET API is used to get the lender using lenderId.

   **Request Parameter:**

   String: {lenderId}

   **Response Body:**

   {
     "email": "string",
     "id": 0,
     "lenderId": "string",
     "name": "string",
     "password": "string",
     "phone": 0,
     "shopName": "string"
   }

***
* `GET: http://localhost:8081/lender/lenders`

   This GET API is used to get the list of lenders from database.

   **Response Body:**
  
   [
     {
       "email": "string",
       "id": 0,
       "lenderId": "string",
       "name": "string",
       "password": "string",
       "phone": 0,
       "shopName": "string"
     }
   ]

***
* `GET: http://localhost:8081/lender/userId/[userId}`

   This GET API is used to get the lender using userId from Database.

   **Request Parameter:**

   integer: {userId}

   **Response Body:**

   {
     "email": "string",
     "id": 0,
     "lenderId": "string",
     "name": "string",
     "password": "string",
     "phone": 0,
     "shopName": "string"
   }

***
* `GET: http://localhost:8081/lender/validatePhoneOrEmail/[phoneOrEmail}`

   This GET API is used to get the lender after validating that the phone no. or email of lender exist in database. If exists then return lender object, otherwise null.

   **Request Parameter:**

   String: {phoneOrEmail}

   **Response Body:**

   {
     "email": "string",
     "id": 0,
     "lenderId": "string",
     "name": "string",
     "password": "string",
     "phone": 0,
     "shopName": "string"
   }
