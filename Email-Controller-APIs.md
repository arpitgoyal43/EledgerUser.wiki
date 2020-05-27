### These are all Email APIs in EledgerUser Project used to send emails to the lender on signup, add new customer and to reset password. These are as follows:
***
* `POST: http://localhost:8081/new-customer`

   This POST request is used to send Email when lender add a new customer.

   **Request Body:** 

   {
     "customerName": "string",
     "email": "string",
     "name": "string"
   }

   **Response Body:**

   "string"
***
* `POST: http://localhost:8081/reset-password`

   This POST request is used to send Email when lender wants to reset the password. An OTP is sent to the registered Email address.

   **Request Body:** 

   {
     "email": "string",
     "name": "string"
   }

   **Response Body:**

   "string"
***
* `POST: http://localhost:8081/signup`

   This POST request is used to send Email when new lender signup to the Eledger.

   **Request Body:** 

   {
     "email": "string",
     "name": "string"
   }

   **Response Body:**

   "string"