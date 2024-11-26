# Object
<pre>
{
  title: { type: String },
  qualifications: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Qualification-Schema" title="Qualification-Schema">Qualification</a>" }], //Example: bachelors in accounting, CPA License, ext
  industry: { type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Industry-Schema" title="Industry-Schema">Industry</a>", required: true }, //Example:Construction, HealthCare,ext
  employer: { type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Employer-Schema" title="Employer-Schema">Employer</a>", required: true }, //Example: Google, Microsoft, ext
  address: { type: mongoose.types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Location-Schema" title="Location-Schema">Location</a>" }, \
  permanentAddress: { type: mongoose.types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Location-Schema" title="Location-Schema">Location</a>" }, \
  careerPostings: {
    internship: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Internship-Schema" title="Internship-Schema">Internship</a>" }],
    job: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/Job-Schema" title="Job-Schema">Job</a>" }],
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
  preferences: {
    notifications: { type: Boolean },//expand this later to time, email, phone, ext
  },
}
</pre>

# Methods (/api/user/admin)
- `GET /:schoolAdminID/` - Gets admins information
- `GET /:schoolAdminID/preferences` Gets admins preferences
- `POST /` Creates admin profile(only allowable by admin) - maybe later allow faculty and staff to "request staff profile to be approved by admin?"
- `PATCH /:schoolAdminID/` Updates admin information (Admin)
- `PATCH /:schoolAdminID/preferences` - Updates admin preferences 
- `Delete /:schoolAdminID/` - Deletes staff