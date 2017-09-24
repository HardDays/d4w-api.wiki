# Create:
 
**Route:** /bookings/create

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

        "coworking_id": 13,

        "begin_work": "09:30",

        "end_work": "15:00",

        "date": "21.01.2017"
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

        "date": "2017-01-21T00:00:00.000Z",

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"
}

* 403 - Forbidden

* 422 - error in fields, or max number of bookings per day reached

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