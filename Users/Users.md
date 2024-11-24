# User based Schemas
- [User Schema](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/User-Schema) 
    Every authenticated user will have a user schema. Then depending on the user they may also have student, Faculty, Staff, Admin, Industry Contact, ext schemas attached with specifics related to those roles. I structured the user database like this because from my experience with other university software, it often struggles with special cases like myself, where I am a student ,staff member, and admin in several of their systems. Often leading to issues where it logs me in as a student when I go to the staff route, or will not let me edit something that I actually have the permission to edit.
- [Student Schema](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Student-Schema) 
    Students will have a student schema attached to their user profile, allowing us to store "student specific" information such as graduation date, major, ext
- [Admin Schema](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Admin-Schema)
    This schema is for System Admins, they will maintain rights for everything, they will also have the ability to change other users access levels
- [Faculty Schema](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Admin-Schema)
    Faculty will have a faculty schema attached to their user profile storing specific faculty information such as classes they are teaching, courses they are involved in ,ext
- [Staff Schema](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Admin-Schema)
    Staff Schema is for administrative/non teaching employees, allowing them to post things like upcoming career events, look up students for advising, and contact Industry Partners
- [Industry Partner Schema](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Admin-Schema)
    The Industry Partner Schemas are for users that have builts a relationship with MSU denver as employers, internship supervisors, ext. Allowing them to create postings and access students resumes who have that information selected to be public. 

