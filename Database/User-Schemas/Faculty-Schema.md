# Object
<pre>
{ 
  schoolFacultyID: { type: String , required: true}, 
  birthdate: { type: Date }, 
  address: { type: mongoose.types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Location-Schema" title="Location-Schema">Location</a>" }, 
  permanentAddress: { type: mongoose.types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Location-Schema" title="Location-Schema">Location</a>" }, 
  universityStructure:{ 
    schools: { type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/School-Schema" title="School-Schema">School</a>" }, 
    department: { type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Department-Schema" title="Department-Schema">Department</a>" }, 
    title: { type: String }, 
    currentCourses: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Course-Schema" title="Course-Schema">Course</a>" }], 
    pastCourses: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Course-Schema" title="Course-Schema">Course</a>" }], 
  }, 
  engagementPostings: { 
    careerFair: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Career-Fair-Schema" title="Career-Fair-Schema">CareerFair</a>" }], 
    internship: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Internship-Schema" title="Internship-Schema">Internship</a>" }], 
    event: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Event-Schema" title="Event-Schema">Event</a>" }], 
    resource: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Resource-Schema" title="Resource-Schema">Resource</a>" }], 
  }, 
  analytics:{ 
    accountCreated: { type: Date , default: Date.now}, 
    lastLogin: { type: Date , default: Date.now}, 
    lastModified: { type: Date , default: Date.now}, 
    status: {  
      active: { type: Boolean , default: true}, 
      statusChangeDate: { type: Date , default: Date.now}, 
    }, 
  }, 
  permissions: { type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Permission-Schema" title="Permission-Schema">Permission</a>" }, 
  dashboard: { 
    resources: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Resource-Schema" title="Resource-Schema">Resource</a>" }], 
    events: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Event-Schema" title="Event-Schema">Event</a>" }], 
    announcements: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Announcement-Schema" title="Announcement-Schema">Announcement</a>" }], 
  }, 
  preferences: { 
    notifications: { type: Boolean },//expand this later to time, email, phone, ext 
  }, 
} 
</pre>
# Methods (/api/user/faculty)
- `GET /:schoolFacultyID/` - Gets faculty information
- `GET /:schoolFacultyID/preferences` Gets faculty preferences
- `POST /` Creates faculty profile(only allowable by admin) - maybe later allow faculty and staff to "request staff profile to be approved by admin?"
- `PATCH /:schoolFacultyID/` Updates faculty information (Admin, This.faculty)
- `PATCH /:schoolFacultyID/preferences` - Updates faculty preferences 
- `Delete /:schoolFacultyID/` - Deletes faculty(or changes status to inactive or terminated)