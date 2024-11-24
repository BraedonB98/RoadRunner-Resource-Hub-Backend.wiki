# Object
{ 
   username: String \
   schoolStaffID: String{Valid if: 90xxxxxxx} \
   address: Location {Valid if: type = location} \
   permanentAddress: Location {Valid if: type = location} \
   schools:[[Schools](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/School-Schema): mongoose.ObjectID] \
   departments: [[Department](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Department-Schema): mongoose.ObjectID]
   advisorFor: [[Students](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Student-Schema): mongoose.ObjectID] \
   createdResources:[[Resource](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Resource-Schema): mongoose.ObjectID] \
   createdEvents:[[Event](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Event-Schema): mongoose.ObjectID] \
} 

# Methods
