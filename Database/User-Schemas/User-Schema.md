# Object
{ \
firstName: String \
middleName: String \
lastName: String \
preferredName: String\
gender: String\
pronouns: String\
imageUrl: String \
email: String \
phoneNumber: String \
password: Password \
studentAccount: [Student](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Student-Schema): mongoose.ObjectID \
facultyAccount: [Faculty](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Faculty-Schema): mongoose.ObjectID \
adminAccount: [Admin](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Admin-Schema): mongoose.ObjectID \
staffAccount: [Staff](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Staff-Schema): mongoose.ObjectID \
partnerAccount: [IndustryPartner](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Industry-Partner-Schema): mongoose.ObjectID \
}

# Methods/Controllers