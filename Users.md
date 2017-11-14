# Get

**Route:** /users/get/<user_id>

**Request:** GET

**Results:**

* 200 - Ok:


{

        "id": 35,

        "email": "admin",

        "first_name": null,

        "last_name": null,

        "phone": null,

        "image_id": null,

        "created_at": "2017-09-22T14:48:25.090Z",

        "updated_at": "2017-09-22T14:48:25.090Z",

        "address": null,

        "coworking_id": null

}

404 - Not found

# Get all

**Route:** /users/get_all

**Request:** GET

**Params:** ?limit=1&offset=10

**Results:**

* 200 - Ok:

{   

   [

      {

        "id": 35,

        "email": "admin",

        "first_name": null,

        "last_name": null,

        "phone": null,

        "image_id": null,

        "created_at": "2017-09-22T14:48:25.090Z",

        "updated_at": "2017-09-22T14:48:25.090Z",

        "address": null,

        "coworking_id": null

      },

      {

        "id": 35,

        "email": "admin",

        "first_name": null,

        "last_name": null,

        "phone": null,

        "image_id": 3,

        "created_at": "2017-09-22T14:48:25.090Z",

        "updated_at": "2017-09-22T14:48:25.090Z",

        "address": "Donetsk",

        "coworking_id": 2

    }

  ]

}

# Check Email

**Route:** /users/check_email

**Params:** ?email=fsfsd

**Request:** GET

**Results:**

* 200 - Ok:

{

     "exists": true

}

# Get My Rates

**Route:** /users/get_my_rates

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:


{

        "id": 5,

        "rated_by": 63,

        "user_id": 66,

        "score": "yes",

        "created_at": "2017-11-08T14:37:54.792Z",

        "updated_at": "2017-11-08T14:37:54.792Z"

}

*403 - Forbidden

# Get Rates

**Route:** /users/get_rates/<user_id>

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:


{

        "id": 5,

        "rated_by": 63,

        "user_id": 66,

        "score": "yes",

        "created_at": "2017-11-08T14:37:54.792Z",

        "updated_at": "2017-11-08T14:37:54.792Z"

}

*404 - Not found

*403 - Forbidden

# Get me

**Route:** /users/get_me

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   

        "id": 35,

        "email": "admin",

        "first_name": null,

        "last_name": null,

        "phone": null,

        "image_id": 3,

        "created_at": "2017-09-22T14:48:25.090Z",

        "updated_at": "2017-09-22T14:48:25.090Z",

        "address": "Donetsk",

        "coworking_id": 2

}

* 403 - Forbidden

# Get my bookings: 

**Route:** /users/get_my_bookings

**Params:** ?limit=1&offset=10&date=25.03.2017

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:


[

      {

        "id": 25,

        "coworking_id": 13,

        "user_id": 35,

        "confirmed": false,

        "begin_work": "09:30",

        "end_work": "15:00",

        "date": "2017-09-25T00:00:00.000Z",

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"

     },

]



* 403 - Forbidden


# Create:
 
**Route:** /users/create

**Request:** POST

**Body:**

{   

        "email": "admin",

        "password": "password",

        "password_confirmation": "password",

        "first_name": null,

        "last_name": null,

        "phone": null,

        "image": "base64",

        "address": "Donetsk"
   
}


**Results:**

* 200 - Ok:

{   

        "id": 35,

        "email": "admin",

        "first_name": null,

        "last_name": null,

        "phone": null,

        "image_id": 3,

        "created_at": "2017-09-22T14:48:25.090Z",

        "updated_at": "2017-09-22T14:48:25.090Z",

        "address": "Donetsk",

        "coworking_id": null

}

# Forgot Password
 
**Route:** /users/forgot_password

**Request:** POST

**Body:**

{   

     "email": "dasasddsa@sfssfd.ru"

}

**Results:**

* 200 - OK
* 404 - Not found

# Change Password
 
**Route:** /users/change_password

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{   

        "old_password": "password",

        "password": "password",

        "password_confirmation": "password"

}

**Results:**

* 200 - Ok:

{

       "status": "ok"

}

# Update Me
 
**Route:** /users/update_me

**Request:** PUT

**Headers:** [Authorization: token]

**Body:**

{   

       "email": "admin",

        "old_password": "password",

        "password": "password",

        "password_confirmation": "password",

        "first_name": null,

        "last_name": null,

        "phone": null,

        "image": "base64",

        "address": "Donetsk"
  
}

**Results:**

* 200 - Ok:

{   

        "id": 35,

        "email": "admin",

        "first_name": null,

        "last_name": null,

        "phone": null,

        "image_id": 3,

        "created_at": "2017-09-22T14:48:25.090Z",

        "updated_at": "2017-09-22T14:48:25.090Z",

        "address": "Donetsk",

        "coworking_id": null

}

* 403 - Forbidden

# Rate

**Route:** /users/rate

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

        "user_id": 66,

        "score": "yes" or "no" or "dont_know"

}

**Results:**

* 200 - Ok:


{
        "id": 5,

        "rated_by": 63,

        "user_id": 66,

        "score": "yes",

        "created_at": "2017-11-08T14:37:54.792Z",

        "updated_at": "2017-11-08T14:37:54.792Z"

}

*404 - Not found

*403 - Forbidden

# Delete Me

**Route:** /users/delete_me

**Request:** DELETE

**Headers:** [Authorization: token]

**Result:**

* 200 - Ok
{

   "status": "ok"

}
