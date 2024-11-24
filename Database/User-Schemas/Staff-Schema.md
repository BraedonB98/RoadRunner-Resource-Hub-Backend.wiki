# Object
{ 
   username: String \
   schoolStaffID: String{Valid if: 90xxxxxxx} \
   address: Location {Valid if: type = location} \
   permanentAddress: Location {Valid if: type = location} \
   schools:[Schools: mongoose.ObjectID] \
   departments: [Department: mongoose.ObjectID]
   advisorFor: [Students: mongoose.ObjectID] \
   createdResources:[Resource: mongoose.ObjectID] \
   createdEvents:[Event: mongoose.ObjectID] \
} 

# Methods
