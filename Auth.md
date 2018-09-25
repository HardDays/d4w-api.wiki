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

# Login Vk:
 
**Route:** /auth/vk

**Request:** POST

**Body:**

{

     "access_token" : "access token from social network"

}

**Results**

* 200 - OK

{

  "token" : "token"

}

401 - Unauthorized

# Login Google:
 
**Route:** /auth/google

**Request:** POST

**Body:**

{

     "access_token" : "access token from social network"

}

**Results**

* 200 - OK

{

  "token" : "token"

}

401 - Unauthorized

# Login Facebook:
 
**Route:** /auth/facebook

**Request:** POST

**Body:**

{

     "access_token" : "access token from social network"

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


