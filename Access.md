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

404 - Not found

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

404 - Not found