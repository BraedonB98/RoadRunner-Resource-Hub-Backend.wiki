# Object
<pre>
{ 
  username: { type: String , required: true, unique: true},  
  schoolStudentID: { type: String , required: true}, 
  birthdate: { type: Date , required: true}, 
  address: { type: mongoose.types.ObjectId, ref: "Location" }, 
  permanentAddress: { type: mongoose.types.ObjectId, ref: "Location" }, 
  alumni: { type: Boolean , required: true}, 
  advisors: [{ type: mongoose.Types.ObjectId, ref: "'<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Staff-Schema" title="Staff-Schema">Staff</a>';" }], 
  academicDetails: { 
    majors: [{ type: mongoose.Types.ObjectId, ref: "[`Major`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Major-Schema)" }], 
    minors: [{ type: mongoose.Types.ObjectId, ref: "[`Minor`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Minor-Schema)" }], 
    certificates: [{ type: mongoose.Types.ObjectId, ref: "[`Certificate`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wikiCertificate-Schema)" }], \
    schools: [{ type: mongoose.Types.ObjectId, ref: "[`School`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/School-Schema)" }], 
    degreeLevel: { type: mongoose.Types.ObjectId, ref: "[`DegreeLevel`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wikiDegree-Level-Schema)" }, \
    graduationDate: { type: Date }, 
    classLevel: { type: mongoose.Types.ObjectId, ref: "[`ClassLevel`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wikiClass-Level-Schema)" }, \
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
    resumes: [{ type: mongoose.Types.ObjectId, ref: "[`Resume`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Resume-Schema)" }], 
    coverLetters: [{ type: mongoose.Types.ObjectId, ref: "[`CoverLetter`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wikiCover-Letter-Schema)" }], \
    portfolio: { type: mongoose.Types.ObjectId, ref: "[`Portfolio`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Portfolio-Schema ) }, \
    linkedIn: { type: String }, 
    personalWebsite: { type: String }, 
    github: { type: String }, 
    stackOverflow: { type: String }, 
    behance: { type: String }, 
    dribbble: { type: String }, 
    other: { type: String }, 
  }, 
  dashboard: { 
    resources: [{ type: mongoose.Types.ObjectId, ref: "[`Resource`]https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wikiResource-Schema" }], \
    events: [{ type: mongoose.Types.ObjectId, ref: "[`Event`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Event-Schema)" }], 
    announcements: [{ type: mongoose.Types.ObjectId, ref: "[`Announcement`](https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wikiAnnouncement-Schema)" }], \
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