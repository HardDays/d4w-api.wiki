# Get
 
**Route:** /access/get_access/<user_id>

**Request:** GET

**Results:**

* 200 - Ok:

{   
        
     "role": "user"
  
}

or

{   
        
     "role": "creator",
    
     "coworking_id": 1
  
}

or

{   
        
     "role": "receptionist",
    
     "coworking_id": 1
  
}

* 404 - Not found

# Get My Access
 
**Route:** /access/get_my_access

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   
        
     "role": "user"
  
}

or

{   
        
     "role": "creator",
    
     "coworking_id": 1
  
}

or

{   
        
     "role": "receptionist",
    
     "coworking_id": 1
  
}

* 404 - Not found

# Request reception access:
 
**Route:** /access/request_access

**Headers:** Authorization: token

**Request:** POST

**Body:**

{   

    "coworking_id": 22

}


**Results:**

* 200 - Ok:

{   

    "id": 3,

    "user_id": 61,

    "coworking_id": 22,

    "created_at": "2017-11-06T11:52:20.788Z",

    "updated_at": "2017-11-06T11:52:20.788Z"


}

* 404 - CWRK not found

# Apply access request:
 
**Route:** /access/apply_request

**Headers:** Authorization: token

**Request:** POST

**Body:**

{   

    "request_id": 22

}


**Results:**

* 200 - Ok:

{   

    "status": "ok"

}

*403 - Forbidden

* 404 - Request not found

# Remove access request:
 
**Route:** /access/remove_request/<request_id>

**Headers:** Authorization: token

**Request:** DELETE

**Body:**

empty

**Results:**

* 200 - Ok:

{   

    "status": "ok"

}

* 403 - Forbidden

* 404 - Request not found

# Grant access by user email
 
**Route:** /access/grant_reception_access

**Headers:** Authorization: token

**Request:** POST

**Body:**

{   

    "coworking_id": 22,

    "email": "email"

}


**Results:**

* 200 - Ok:

{   

    "id": 3,

    "user_id": 61,

    "coworking_id": 22,

    "created_at": "2017-11-06T11:52:20.788Z",

    "updated_at": "2017-11-06T11:52:20.788Z"


}

* 404 - CWRK not found

# Remove user access

**Route:** /access/remove_user_access

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

    "user_id": 1

}

**Results:**

* 200 - Ok:


{

   "status": "ok"

}


* 401 - Forbidden

