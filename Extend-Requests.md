# Create:
 
**Route:** /extend_requests/create

**Headers:** Authorization: token

**Request:** POST

**Body:**

{   

    "booking_id": 22,

    "extend_time": "00:30"

}


**Results:**

* 200 - Ok:

{   

    "id": 3,

    "user_id": 61,

    "booking_id": 22,

    "extend_time": "00:30",

    "created_at": "2017-11-06T11:52:20.788Z",

    "updated_at": "2017-11-06T11:52:20.788Z"


}

* 403 - Forbidden

* 404 - Booking not found

# Apply:
 
**Route:** /extend_requests/apply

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

