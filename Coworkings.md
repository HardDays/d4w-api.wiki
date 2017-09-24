# Get
 
**Route:** /coworkings/get/<coworking_id>

**Request:** GET

**Headers:** [Authorization: token]

**Params:** ?limit=10&offset=10&creator_id=1&full_name=aaa&description=bbb&address=ccc&additional_info=ddd&begin_work=10:20&end_work=15:30&working_days[]=Monday&working_days[]=Sunday&free=true&date=25.01.1994

free=true and date should be together

begin_work, end_work - working time from begin_work to end_work

**Results:**

* 200 - Ok:

{   
        
        "id": 25,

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

        "creator_id": 1,

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"
}

404 - Not found

# Create
 
**Route:** /coworkings/create

**Request:** POST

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

        ]
    
}

**Results:**

* 200 - Ok:

{   
        
        "id": 25,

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

        "creator_id": 1,

        "created_at": "2017-09-24T09:21:07.287Z",

        "updated_at": "2017-09-24T09:21:07.287Z"
}

