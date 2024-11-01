### API Design for Mun-e

base: `/api/v1/`

#### 1. **User Authentication**
- **POST /auth/register**
  - **Description:** Register a new user.
  - **Request Body:**
    ```json
    {
      "email": "user@example.com",
      "password": "Password123",
      "name": "John Doe"
    }
    ```
  - **Response:**
    ```json
    {
      "accesstoken": "jwt-token",
    }
    ```

- **POST /auth/login**
  - **Description:** Authenticate an existing user.
  - **Request Body:**
    ```json
    {
      "email": "user@example.com",
      "password": "Password123"
    }
    ```
  - **Response:**
    ```json
    {
      "accesstoken": "jwt-token",
    }
    ```

- **POST /auth/logout**
  - **Description:** Logout the current user.
  - **Request Header:**
    ```json
    {
      "Authorization": "Bearer jwt-token"
    }
    ```
  - **Response:**
    ```json
    {
      "message": "User logged out successfully."
    }
    ```

#### 2. **User Profile**
- **GET /user/profile**
  - **Description:** Retrieve the current user's profile.
  - **Request Header:**
    ```json
    {
      "Authorization": "Bearer jwt-token"
    }
    ```
  - **Response:**
    ```json
    {
      "userId": "12345",
      "email": "user@example.com",
      "name": "John Doe",
      "photo": "url-to-photo",
      "bio": "This is a sample bio."
    }
    ```

- **PUT /user/profile**
  - **Description:** Update the user's profile information.
  - **Request Header:**
    ```json
    {
      "Authorization": "Bearer jwt-token"
    }
    ```
  - **Request Body:**
    ```json
    {
      "name": "John Doe",
      "photo": "url-to-photo",
      "bio": "This is a new bio."
    }
    ```
  - **Response:**
    ```json
    {
      "message": "Profile updated successfully."
    }
    ```

- **Get User Profile /api/v1/users/me**
  - **Description:**Get the user's profile information.
  - **Request Header:**
    ```json
    {
      "Authorization": "Bearer jwt-token"
    }
    ```
  - **Request Body:**
    ```json
    {
     "name": "John Doe",
     "phone": "+1234567890",
     "address": "123 Main St"
    }
    ```
  - **Response:**
    ```json
    {
      "message": "Profile updated successfully."
    }
    ```


#### 3. **Contacts**
- **GET /contacts/search**
  - **Description:** Search for contacts by username, phone number, or email.
  - **Request Query Parameters:**
    ```
    query=<search-term>
    ```
  - **Response:**
    ```json
    [
      {
        "userId": "12345",
        "name": "John Doe",
        "username": "johndoe",
        "photo": "url-to-photo"
      },
      ...
    ]
    ```

- **POST /contacts/add**
  - **Description:** Add a contact.
  - **Request Header:**
    ```json
    {
      "Authorization": "Bearer jwt-token"
    }
    ```
  - **Request Body:**
    ```json
    {
      "contactId": "67890"
    }
    ```
  - **Response:**
    ```json
    {
      "message": "Contact added successfully."
    }
    ```

#### 4. **Bank Accounts and Debit Cards**
- **POST /bank/link**
  - **Description:** Link a new bank account.
  - **Request Header:**
    ```json
    {
      "Authorization": "Bearer jwt-token"
    }
    ```
  - **Request Body:**
    ```json
    {
      "accountNumber": "123456789",
      "routingNumber": "987654321",
      "bankName": "Bank of Example"
    }
    ```
  - **Response:**
    ```json
    {
      "message": "Bank account linked successfully."
    }
    ```

- **POST /card/link**
  - **Description:** Link a new debit card.
  - **Request Header:**
    ```json
    {
      "Authorization": "Bearer jwt-token"
    }
    ```
  - **Request Body:**
    ```json
    {
      "cardNumber": "1234 5678 9876 5432",
      "expiryDate": "12/25",
      "cvv": "123"
    }
    ```
  - **Response:**
    ```json
    {
      "message": "Debit card linked successfully."
    }
    ```

#### 5. **Transactions**
- **POST /transactions/send**
  - **Description:** Send money to another user.
  - **Request Header:**
    ```json
    {
      "Authorization": "Bearer jwt-token"
    }
    ```
  - **Request Body:**
    ```json
    {
      "recipientId": "67890",
      "amount": 100.0,
      "memo": "For dinner"
    }
    ```
  - **Response:**
    ```json
    {
      "message": "Transaction successful."
    }
    ```

- **GET /transactions/history**
  - **Description:** Retrieve the transaction history.
  - **Request Header:**
    ```json
    {
      "Authorization": "Bearer jwt-token"
    }
    ```
  - **Response:**
    ```json
    [
      {
        "transactionId": "abc123",
        "date": "2023-07-12",
        "amount": 100.0,
        "recipient": "67890",
        "status": "Completed"
      },
      ...
    ]
    ```



#### 3. Payment Transactions
**Send Payment**
```http
POST /api/v1/payments/send
Authorization: Bearer {token}
Content-Type: application/json

{
  "recipient": "$cashtag_or_email_or_phone",
  "amount": 100.00,
  "currency": "USD",
  "note": "For dinner"
}
```
**Receive Payment**
```http
POST /api/v1/payments/receive
Authorization: Bearer {token}
Content-Type: application/json

{
  "sender": "$cashtag_or_email_or_phone",
  "amount": 100.00,
  "currency": "USD"
}
```
**Get Payment History**
```http
GET /api/v1/payments/history
Authorization: Bearer {token}
```

#### 4. Business Transactions
**Business Payment**
```http
POST /api/v1/business/payments
Authorization: Bearer {token}
Content-Type: application/json

{
  "customer_id": "customer_id",
  "amount": 100.00,
  "currency": "USD",
  "description": "Product purchase"
}
```
**Get Business Payment History**
```http
GET /api/v1/business/payments/history
Authorization: Bearer {token}
```



### User Stories for Mun-e

1. **Onboarding**
   - **As a new user, I want to be guided through an onboarding process, so I can understand the app's features and how to use them.**
   - **As a new user, I want to see an introduction to the app's features, so I know what to expect from Mun-e.**

2. **Create Account**
   - **As a potential user, I want to create a new Mun-e account using my email and password or my social media account, so I can start using the app.**

3. **Login**
   - **As a registered user, I want to log in using my email/username and password, so I can access my Mun-e account.**

4. **Account Settings**
   - **As a user, I want to access and edit my account profile information (name, photo, bio), so I can keep my profile up to date.**
   - **As a user, I want to provide feedback about the app, so I can share my thoughts and suggestions.**

5. **Security**
   - **As a user, I want to enable two-factor authentication and manage other security settings, so I can keep my account secure.**

6. **Search & Add Contacts**
   - **As a user, I want to search for other Mun-e users by username, phone number, or email address, so I can add them as contacts.**
   - **As a user, I want to add contacts, so I can easily send money to people I know.**

7. **Linked Bank Accounts & Debit Card Integration**
   - **As a user, I want to securely link my bank account(s) to my Mun-e account, so I can perform seamless money transfers and direct deposits.**
   - **As a user, I want to link my debit card to my Mun-e account, so I can make online payments and use a physical or virtual Mun-e debit card.**

8. **Dashboard**
   - **As a user, I want to see an overview of my current balance on the dashboard, so I can quickly understand my financial status.**

9. **Send Money**
   - **As a user, I want to initiate a money transfer to another Mun-e user by selecting the recipient from my contact list or entering their details, so I can send money easily.**
   - **As a user, I want to specify the amount of money I want to send, so I can control my transactions.**
   - **As a user, I want to add an optional memo to my money transfer, so I can provide additional context.**

10. **Transaction History**
    - **As a user, I want to view a complete history of my money transfers, including dates, amounts, and recipients, so I can track my transactions.**
    - **As a user, I want to filter my transaction history by dates, amounts, and recipients, so I can easily find specific transactions.**

11. **Direct Deposit**
    - **As a user, I want to securely link my employer's direct deposit information to my Mun-e account, so I can receive paychecks electronically.**
    - **As a user, I want to enter my bank routing number and account number for direct deposit setup, so I can set up direct deposit easily.**
    - **As a user, I want a clear verification process to confirm my bank account details for direct deposit, so I can ensure my details are correct.**

12. **Transparency & Fees**
    - **As a user, I want to be clearly informed of any transaction fees before confirming a transaction, so I can make informed decisions.**

13. **Mobile Optimization**
    - **As a user, I want the app to be optimized for mobile devices, so I can have a seamless user experience on my smartphone or tablet.**

14. **Customer Support**
    - **As a user, I want responsive customer support channels like in-app chat, email, and phone, so I can get help when needed.**

This API design and set of user stories will provide a clear roadmap for the development and ensure a comprehensive and user-centric approach to building Mun-e.