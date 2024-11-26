# Object
<pre>
{ 
  username: { type: String , required: true, unique: true},  
  schoolStudentID: { type: String , required: true}, 
  birthdate: { type: Date , required: true}, 
  address: { type: mongoose.types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Location-Schema" title="Location-Schema">Location</a>" }, 
  permanentAddress: { type: mongoose.types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Location-Schema" title="Location-Schema">Location</a>" }, 
  alumni: { type: Boolean , required: true}, 
  advisors: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Staff-Schema" title="Staff-Schema">Staff</a>" }], 
  academicDetails: { 
    majors: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Major-Schema" title="Major-Schema">Major</a>" }], 
    minors: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Minor-Schema" title="Minor-Schema">Minor</a>" }], 
    certificates: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Certificate-Schema" title="Certificate-Schema">Certificate</a>)" }], \
    schools: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/School-Schema" title="School-Schema">School</a>" }], 
    degreeLevel: { type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Degree-Level-Schema" title="Degree-Level-Schema">Degree-Level</a>" }, \
    graduationDate: { type: Date }, 
    classLevel: { type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Class-Level-Schema" title="Class-Level-Schema">Class-Level</a>" }, \
    GPA: { type: Number }, 
  }, 
  analytics:{ 
    accountCreated: { type: Date , default: Date.now}, 
    lastLogin: { type: Date , default: Date.now}, 
    lastModified: { type: Date , default: Date.now}, 
    //engagement: { type: Number }, 
    //careerReadiness: { type: Number }, 
    //academicSuccess: { type: Number}, 
    status: { 
      active: { type: Boolean , default: true}, 
      statusChangeDate: { type: Date , default: Date.now}, 
    }, 
  }, 
  careerProfile:{ 
    resumes: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Resume-Schema" title="Resume-Schema">Resume</a>" }], 
    coverLetters: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Cover-Letter-Schema" title="Cover-Letter-Schema">Cover-Letter</a>" }], \
    portfolio: { type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Portfolio-Schema" title="Portfolio-Schema">Portfolio</a> }, \
    linkedIn: { type: String }, 
    personalWebsite: { type: String }, 
    github: { type: String }, 
    stackOverflow: { type: String }, 
    behance: { type: String }, 
    dribbble: { type: String }, 
    other: { type: String }, 
  }, 
  dashboard: { 
    resources: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Resource-Schema" title="Resource-Schema">Resource</a>" }], \
    events: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Event-Schema" title="Event-Schema">Event</a>" }], 
    announcements: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Announcement-Schema" title="Announcement-Schema">Announcement</a>" }], \
  }, 
  preferences: { 
    notifications: { type: Boolean },//expand this later to time, email, phone, ext 
  }, 
} 
</pre>
 
# Methods (/api/users/students/)
- `GET /:schoolStudentID` - gets information about the student by their student ID. (Should only allow to be ran by admin, faculty(who teach a class of theirs), staff(who are advisors to student))
- `GET/:schoolStudentID/preferences` - gets all preferences of the student (should only be accessible by student) 
- `POST /` - Create a new student
- `Patch /:schoolStudentID` - Update students information
- `Patch /:schoolStudentID/preferences` - update students preferences
- `Patch /:schoolStudentID/graduates` - Change alumni from false to true
- `Delete /:schoolStudentID/` - Deletes student(or changes status to inactive or terminated)