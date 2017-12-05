# Get:
 
**Route:** /bookings/get/<booking_id>

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   
        
        "id": 25,

        "coworking_id": 13,

        "user_id": 35,

        "is_visit_confirmed": false,

        "is_user_canceling" : false,

        "is_user_leaving": false,

        "is_extend_pending" : false,

        "visitors_count": 1,

        "begin_date": "2017-11-08T13:00",

        "end_date": "2017-11-08T15:00",

        "visit_time: "2017-11-08T13:00",

        "leave_time": null,

        "seat_number": 3,
    
        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"
}

* 403 - Forbidden

# Get Extend Requests:
 
**Route:** /bookings/get_extend_requests/<booking_id>

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   
        
        "id": 25,

        "booking_id": 13,

        "user_id": 35,

        "extend_time": "02:25",
    
        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"
}

* 403 - Forbidden


# Create:
 
**Route:** /bookings/create

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

        "coworking_id": 13,

        "visitors_count": 1,

        "begin_date": "2017-11-08T13:00",

        "end_date": "2017-11-08T15:00"
}

**Results:**

* 200 - Ok:

{   
        
        "id": 25,

        "coworking_id": 13,

        "user_id": 35,

        "is_visit_confirmed": false,

        "is_user_canceling" : false,

        "is_user_leaving": false,

        "is_extend_pending" : false,

        "visitors_count": 1,

        "begin_date": "2017-11-08T13:00",

        "end_date": "2017-11-08T15:00",

        "visit_time: null,

        "leave_time": null,

        "seat_number": 3,

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"
}

* 403 - Forbidden

# Confirm Visit:
 
**Route:** /bookings/confirm_visit

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

        "booking_id": 25

}

**Results:**

* 200 - Ok:

{   
        
        "id": 25,

        "coworking_id": 13,

        "user_id": 35,

        "is_visit_confirmed": true,

        "is_closed": false,

        "is_user_canceling" : false,

        "is_user_leaving": false,

        "is_extend_pending" : false,

        "visitors_count": 1,

        "begin_date": "2017-11-08T13:00",

        "end_date": "2017-11-08T15:00",
     
        "visit_time: "2017-11-08T13:00",

        "leave_time": null,

        "seat_number": 3,

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"
}

* 403 - Forbidden

# Confirm Finish:
 
**Route:** /bookings/confirm_finish

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

        "booking_id": 25

}

**Results:**

* 200 - Ok:

{   
        
        "id": 25,

        "coworking_id": 13,

        "user_id": 35,

        "is_visit_confirmed": true,

        "is_closed": true,

        "is_user_canceling" : false,

        "is_user_leaving": false,

        "is_extend_pending" : false,

        "visitors_count": 1,

        "begin_date": "2017-11-08T13:00",

        "end_date": "2017-11-08T15:00",

        "leave_time": "2017-11-08T15:05:59.235Z",

        "seat_number": 3,

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"
}

* 403 - Forbidden


# Extend booking for more time:
 
**Route:** /bookings/extend_booking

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

# Cancel booking
 
**Route:** /bookings/cancel_booking

**Headers:** Authorization: token

**Request:** POST

**Body:**

{   

    "booking_id": 22

}


**Results:**

* 200 - Ok:

* 403 - Forbidden

* 404 - Booking not found

# Leave coworking
 
**Route:** /bookings/leave_coworking

**Headers:** Authorization: token

**Request:** POST

**Body:**

{   

    "booking_id": 22

}


**Results:**

* 200 - Ok:

* 403 - Forbidden

* 404 - Booking not found

# Apply booking extend request:
 
**Route:** /bookings/apply_extend_request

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

* 403 - Forbidden

* 404 - Request not found


# Validate booking:
 
**Route:** /bookings/validate_booking

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

         "booking_id" : 2

}

**Results:**

* 200 - Ok:

{   
         
         "id": 5,

        "activity_id": 12,

        "date": "0022-01-01T00:00:00.000Z",

        "num_of_participants": 2,

        "is_validated": false,

        "created_at": "2017-08-16T16:48:56.921Z",

        "updated_at": "2017-08-16T16:48:56.921Z",

        "user_id": 29

}

* 403 - Forbidden

* 404 - not found

# Update:
 
**Route:** /bookings/update/<booking_id>

**Headers:** [Authorization: token]

**Request:** PUT

**Body:**

{

        "begin_work": "09:30",

        "end_work": "15:00",

        "date": "21.01.2018"

}

**Results:**

* 200 - Ok:

{   
         
         "id": 25,

        "coworking_id": 13,

        "user_id": 35,

        "confirmed": false,

        "begin_work": "09:30",

        "end_work": "15:00",

        "date": "2018-01-21T00:00:00.000Z",

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"

}

* 403 - Forbidden

* 404 - not found

* 422 - error in fields, or max number of bookings per day reached


# Delete:
 
**Route:** /bookings/delete/<booking_id>

**Request:** DELETE

**Headers:** [Authorization: token]

**Results**

* 204 - OK
* 403 - Forbidden
* 404 - Not found