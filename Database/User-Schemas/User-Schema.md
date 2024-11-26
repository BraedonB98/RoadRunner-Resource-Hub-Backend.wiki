# Object
```
{ 
    firstName: String 
    middleName: String 
    lastName: String 
    username: String 
    preferredName: String
    gender: String
    pronouns: String
    imageUrl: String 
    email: String 
    phoneNumber: String 
    password: Password 
    studentAccount: [`Student`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Student-Schema): mongoose.ObjectID 
    facultyAccount: [`Faculty`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Faculty-Schema): mongoose.ObjectID 
    adminAccount: [`Admin`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Admin-Schema): mongoose.ObjectID 
    staffAccount: [`Staff`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Staff-Schema): mongoose.ObjectID 
    contactAccount: [`IndustryPartner`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Industry-Contact-Schema): mongoose.ObjectID 
}
```

# Methods/Controllers (/api/user)
- `POST /createUser` - creates a new user account, will default to a student account, will require an @msudenver.edu email(!Needs to be implemented)
- `POST /login` - will login the user if the credentials are correct, return them an authorization token
- `Patch /:userId/info/photo` - Require: authenicated user with either admin or actual user - allow a user to change their profile picture
- `Patch /:userId/info` - Allow user to update information such as address
- `USE /students` - See [Student-Schema](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Student-Schema)
- `USE /faculty` - See [Faculty-Schema](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Faculty-Schema)
- `USE /admin` - See [Admin-Schema](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Admin-Schema)
- /
