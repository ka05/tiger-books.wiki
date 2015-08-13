# Core Objects
Book#{  
}  
User1{  
}  
User2{  
}  
# Side Objects
Comments{  
SubjectUser,  
Writer,  
Text  
}  
Ratings{  
SubjectUser,  
Writer,  
Rating  
*update to include aggregation of ratings  
}  
Admins{  
*not sure if we need this  
}  
Security Clearance Tolerance Lookup{  
*Two systems: information access level and user access level.  
Admin --> All the power  

Mod --> Comment deletion

General User --> Account creation, comment, rating, book posting, book removal.
*not sure how to do the book posting and book removal. 

}
Tokens for access{
user,
time,
accessGranted,
Accesslevel,
*...
}