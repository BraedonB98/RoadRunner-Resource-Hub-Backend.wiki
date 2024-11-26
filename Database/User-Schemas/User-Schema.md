# Object
<pre>
{ 
  firstName: { type: String , required: true},
  middleName: { type: String },
  lastName: { type: String , required: true},
  userName: { type: String , required: true, unique: true},
  preferredName: { type: String },
  gender: { type: String },
  pronouns: { type: String },
  imageUrl: { type: String },
  email: { type: String , required: true, unique: true, validate: [isEmail, 'invalid email']},
  phoneNumber: { type: String , required: true, unique: true, validate: [isMobilePhone, 'invalid phone number']},
  password: { type: String , required: true, validate: [isStrongPassword, 'password is not strong enough']},
  studentAccount: {type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Student-Schema" title="Student-Schema">Student</a>"},
  facultyAccount: {type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Faculty-Schema" title="Faculty-Schema">Faculty</a>"},
  adminAccount: {type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Admin-Schema" title="Admin-Schema">Admin</a>"},
  staffAccount: {type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Staff-Schema" title="Staff-Schema">Staff</a>"},
  contactAccount: {type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Industry-Contact-Schema" title="Industry-Contact-Schema">Location</a>"},
}
</pre>

# Methods/Controllers (/api/user)
- `POST /createUser` - creates a new user account, will default to a student account, will require an @msudenver.edu email(!Needs to be implemented)
- `POST /login` - will login the user if the credentials are correct, return them an authorization token
- `Patch /:userId/info/photo` - Require: authenicated user with either admin or actual user - allow a user to change their profile picture
- `Patch /:userId/info` - Allow user to update information such as address
- `USE /students` - See [Student-Schema](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Student-Schema)
- `USE /faculty` - See [Faculty-Schema](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Faculty-Schema)
- `USE /admin` - See [Admin-Schema](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Admin-Schema)
- /
