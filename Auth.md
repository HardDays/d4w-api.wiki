# Login:
 
**Route:** /auth/login

**Request:** POST

**Body:**

{

     "email" : "email",
     
     "password" : "password"

}

**Results**

* 200 - OK

{

  "token" : "token"

}

401 - Unauthorized

# Logout:
 
**Route:** /auth/logout

**Request:** POST

**Headers:** [Authorization: token]

**Results**

* 204 - OK


