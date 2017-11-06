# Create:
 
**Route:** /work_requests/create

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

# Apply:
 
**Route:** /work_requests/apply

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

