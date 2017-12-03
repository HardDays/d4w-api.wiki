# Get all
 
**Route:** /coworkings/get_all

**Request:** GET

**Headers:** [Authorization: token]

**Params:** ?limit=10&offset=10&creator_id=1&full_name=aaa&description=bbb&address=ccc&additional_info=ddd&begin_work=10:20&end_work=15:30&working_days[]=Monday&working_days[]=Sunday&free=true&begin_date=25.01.1994&end_date=25.01.1994&lat=10.2&lng=20.3&radius=1

radius in km

if lat and lng specified, it returns "distance" to coworking for each object

free=true and date should be together

begin_work, end_work - working time from begin_work to end_work

**Results:**

* 200 - Ok:

[

    {   
        
        "id": 25,

        "full_name": "ds",

        "short_name": "aa",

        "address": "addr",

        "lat": 23.0323,
   
        "lng": 55.2223,

        "description": "ddd",

        "contacts": "vk.com",

        "additional_info": "pe4enki",

        "price": 228,
      
        "capacity": 5,

        "category": "cat",

        "sub_category": "sub_cat",

        "working_days": [

            {

                "day": "Monday",

                "begin_work": "11:30",

                "end_work": "15:30"

            }

        ],

        "amenties": ["free_coffee", "coffee", "free_printing", "conference_room", "outdoor_space", "extra_monitor", "nap_room", "pet_friendly", "kitchen", "bike_storage", "free_parking", "parking", "snacks", "whiteboards", "standing_desk", "mail_service", "phone_booth"],

        "images": [id1, id2, ...],

        "image_id": 222,

        "creator_id": 1,

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"

    },

]

Each amenty described in two fields:

"name": - type of amenty

"description" - description

# Get all
 
**Route:** /coworkings/get_all

**Request:** GET

**Headers:** [Authorization: token]

**Params:** ?limit=10&offset=10&creator_id=1&full_name=aaa&description=bbb&address=ccc&additional_info=ddd&begin_work=10:20&end_work=15:30&working_days[]=Monday&working_days[]=Sunday&free=true&begin_date=25.01.1994&end_date=25.01.1994&lat=10.2&lng=20.3&radius=1

radius in km

if lat and lng specified, it returns "distance" to coworking for each object

free=true and date should be together

begin_work, end_work - working time from begin_work to end_work

**Results:**

* 200 - Ok:

[

    {   
        
        "id": 25,

        "full_name": "ds",

        "short_name": "aa",

        "address": "addr",

        "lat": 23.0323,
   
        "lng": 55.2223,

        "description": "ddd",

        "contacts": "vk.com",

        "additional_info": "pe4enki",

        "price": 228,
      
        "capacity": 5,

        "category": "cat",

        "sub_category": "sub_cat",

        "working_days": [

            {

                "day": "Monday",

                "begin_work": "11:30",

                "end_work": "15:30"

            }

        ],

        "amenties": ["free_coffee", "coffee", "free_printing", "conference_room", "outdoor_space", "extra_monitor", "nap_room", "pet_friendly", "kitchen", "bike_storage", "free_parking", "parking", "snacks", "whiteboards", "standing_desk", "mail_service", "phone_booth"],

        "images": [id1, id2, ...],

        "image_id": 222,

        "creator_id": 1,

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"

    },

]

Each amenty described in two fields:

"name": - type of amenty

"description" - description

# Get all paged
 
**Route:** /coworkings/get_all_paged

**Request:** GET

**Headers:** [Authorization: token]

**Params:** ?limit=10&offset=10&creator_id=1&full_name=aaa&description=bbb&address=ccc&additional_info=ddd&begin_work=10:20&end_work=15:30&working_days[]=Monday&working_days[]=Sunday&free=true&begin_date=25.01.1994&end_date=25.01.1994&lat=10.2&lng=20.3&radius=1

radius in km

if lat and lng specified, it returns "distance" to coworking for each object

free=true and date should be together

begin_work, end_work - working time from begin_work to end_work

**Results:**

* 200 - Ok:

{

  "count": 123,

  "coworkings": [

    {   
        
        "id": 25,

        "full_name": "ds",

        "short_name": "aa",

        "address": "addr",

        "lat": 23.0323,
   
        "lng": 55.2223,

        "description": "ddd",

        "contacts": "vk.com",

        "additional_info": "pe4enki",

        "price": 228,
      
        "capacity": 5,

        "category": "cat",

        "sub_category": "sub_cat",

        "working_days": [

            {

                "day": "Monday",

                "begin_work": "11:30",

                "end_work": "15:30"

            }

        ],

        "amenties": ["free_coffee", "coffee", "free_printing", "conference_room", "outdoor_space", "extra_monitor", "nap_room", "pet_friendly", "kitchen", "bike_storage", "free_parking", "parking", "snacks", "whiteboards", "standing_desk", "mail_service", "phone_booth"],

        "images": [id1, id2, ...],

        "image_id": 222,

        "creator_id": 1,

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"

    },

  ]

}
Each amenty described in two fields:

"name": - type of amenty

"description" - description


# Get
 
**Route:** /coworkings/get/<coworking_id>

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:

{   
        
        "id": 25,

        "full_name": "ds",

        "short_name": "aa",

        "address": "addr",

        "lat": 23.0323,
   
        "lng": 55.2223,

        "description": "ddd",

        "contacts": "vk.com",

        "additional_info": "pe4enki",

        "price": 228,
      
        "capacity": 5,

        "category": "cat",

        "sub_category": "sub_cat",

        "category": "cat",

        "sub_category": "sub_cat",

        "working_days": [

            {

                "day": "Monday",

                "begin_work": "11:30",

                "end_work": "15:30"

            }

        ],

        "amenties": ["free_coffee", "coffee", "free_printing", "conference_room", "outdoor_space", "extra_monitor", "nap_room", "pet_friendly", "kitchen", "bike_storage", "free_parking", "parking", "snacks", "whiteboards", "standing_desk", "mail_service", "phone_booth"],

        "images": [id1, id2, ...],

        "image_id": 222,

        "creator_id": 1,

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"
}

404 - Not found



# Get Rates

**Route:** /coworkings/get_rates/<coworking_id>

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:


{
        "id": 5,

        "coworking_id": 66,

        "user_id": 22,

        "score": "yes",

        "created_at": "2017-11-08T14:37:54.792Z",

        "updated_at": "2017-11-08T14:37:54.792Z"

}

*404 - Not found

*403 - Forbidden

# Get coworking bookings 

**Route:** /coworkings/get_bookings/<coworking_id>

**Params:** ?limit=1&offset=10&date=date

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

          "date": "2017-01-21T00:00:00.000Z",

          "created_at": "2017-09-24T09:21:07.287Z",

         "updated_at": "2017-09-24T09:21:07.287Z"

       },

]


* 403 - Unauthorized

# Get coworking workers

**Route:** /coworkings/get_accessed_users/<coworking_id>

**Params:** ?limit=1&offset=10

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:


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

        "coworking_id": 2

     },
     ...
]


* 403 - Unauthorized
* 404 - Cwrk not found

# Get coworking worker requests

**Route:** /coworkings/get_access_requests/<coworking_id>

**Params:** ?limit=1&offset=10

**Request:** GET

**Headers:** [Authorization: token]

**Results:**

* 200 - Ok:


[

    {

       "id": 3,

       "user_id": 61,

       "coworking_id": 22,

        "created_at": "2017-11-06T11:52:20.788Z",

        "updated_at": "2017-11-06T11:52:20.788Z"

    },

    ...
]


* 401 - Forbidden


# Create
 
**Route:** /coworkings/create

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

Day - Sunday, Monday, Tuesday ... etc

{    
       
        "first_name": "fff",
         
        "last_name": "111",

        "phone": "12223332",   
  
        "email": "email",

        "password": "password",

        "password_confirmation": "password",

        "full_name": "ds",

        "short_name": "aa",

        "address": "addr",

        "description": "ddd",

        "contacts": "vk.com",

        "additional_info": "pe4enki",

        "price": 228,
      
        "capacity": 5,

        "working_days": [

            {

                "day": "Monday",

                "begin_work": "11:30",

                "end_work": "15:30"

            }

        ],

        "amenties": ["free_coffee", "coffee", "free_printing", "conference_room", "outdoor_space", "extra_monitor", "nap_room", "pet_friendly", "kitchen", "bike_storage", "free_parking", "parking", "snacks", "whiteboards", "standing_desk", "mail_service", "phone_booth"],

        "images": ["base641", "base642", ...],

        "image": "base64"
    
}

**Results:**

* 200 - Ok:

{   
        
        "id": 25,

        "full_name": "ds",

        "short_name": "aa",

        "address": "addr",

        "lat": 23.0323,
   
        "lng": 55.2223,

        "description": "ddd",

        "contacts": "vk.com",

        "additional_info": "pe4enki",

        "price": 228,
      
        "capacity": 5,

        "working_days": [

            {

                "day": "Monday",

                "begin_work": "11:30",

                "end_work": "15:30"

            }

        ],

        "amenties": ["free_coffee", "coffee", "free_printing", "conference_room", "outdoor_space", "extra_monitor", "nap_room", "pet_friendly", "kitchen", "bike_storage", "free_parking", "parking", "snacks", "whiteboards", "standing_desk", "mail_service", "phone_booth"],

        "images": [id1, id2, ...],
 
         "image_id": 222,

        "creator_id": 1,

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"
}

# Update
 
**Route:** /coworkings/update/<coworking_id>

**Request:** PUT

**Headers:** [Authorization: token]

**Body:**

Day - Sunday, Monday, Tuesday ... etc

{    

        "email": "email",

        "password": "password",

        "password_confirmation": "password",

        "full_name": "ds",

        "short_name": "aa",

        "address": "addr",

        "description": "ddd",

        "contacts": "vk.com",

        "additional_info": "pe4enki",

        "price": 228,
      
        "capacity": 5,

        "working_days": [

            {

                "day": "Monday",

                "begin_work": "11:30",

                "end_work": "15:30"

            }

        ],

        "amenties": ["free_coffee", "coffee", "free_printing", "conference_room", "outdoor_space", "extra_monitor", "nap_room", "pet_friendly", "kitchen", "bike_storage", "free_parking", "parking", "snacks", "whiteboards", "standing_desk", "mail_service", "phone_booth"],

        "images": ["base641", "base642", ...],
    
        "image": "base64"

}

**Results:**

* 200 - Ok:

{   
        
        "id": 25,

        "full_name": "ds",

        "short_name": "aa",

        "address": "addr",

        "lat": 23.0323,
   
        "lng": 55.2223,

        "description": "ddd",

        "contacts": "vk.com",

        "additional_info": "pe4enki",

        "price": 228,
      
        "capacity": 5,

        "working_days": [

            {

                "day": "Monday",

                "begin_work": "11:30",

                "end_work": "15:30"

            }

        ],

        "amenties": ["free_coffee", "coffee", "free_printing", "conference_room", "outdoor_space", "extra_monitor", "nap_room", "pet_friendly", "kitchen", "bike_storage", "free_parking", "parking", "snacks", "whiteboards", "standing_desk", "mail_service", "phone_booth"],

        "images": [id1, id2, ...],

        "image_id": 222,

        "creator_id": 1,

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"
}

403 - Forbidden

404 - Not found

# Rate

**Route:** /coworkings/rate

**Request:** POST

**Headers:** [Authorization: token]

**Body:**

{

        "coworking_id": 66,

        "user_id": 22,

        "score": "yes" or "no" or "dont_know"

}

**Results:**

* 200 - Ok:


{
        "id": 5,

        "coworking_id": 66,

        "user_id": 22,

        "score": "yes",

        "created_at": "2017-11-08T14:37:54.792Z",

        "updated_at": "2017-11-08T14:37:54.792Z"

}

*404 - Not found

*403 - Forbidden
