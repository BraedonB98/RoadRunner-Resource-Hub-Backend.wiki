# Object
{ 
   username: String \
   schoolStudentID: String{Valid if: 90xxxxxxx} \
   birthday: Date{Valid if: type=Date} \
   address: Location {Valid if: type = location} \
   permanentAddress: Location {Valid if: type = location} \
   alumni: Boolean \
   Advisors:[Staff: mongoose.ObjectID] \
   majors:[Majors: mongoose.ObjectID] \
   minors:[Minors: mongoose.ObjectID] \
   certificates:[Certificates: mongoose.ObjectID] \
   schools:[Schools: mongoose.ObjectID] \
   degreeLevel[DegreeLevel: mongoose.ObjectID] \
   graduationDate: Date \
   classLevel[ClassLevel: mongoose.ObjectID] \
   GPA: String{Valid if: 1<=GPA<=4} \
   savedResources:[Resource: mongoose.ObjectID] \
   savedEvents:[Event: mongoose.ObjectID] \
} 

# Methods