# Object
{ \
&nbsp;&nbsp;&nbsp;  title: { type: String }, \
&nbsp;&nbsp;&nbsp;  qualifications: [{ type: mongoose.Types.ObjectId, ref: "Qualification" }], //Example: bachelors in accounting, CPA License, ext \
&nbsp;&nbsp;&nbsp;  industry: { type: mongoose.Types.ObjectId, ref: "Industry", required: true }, //Example:Construction, HealthCare,ext \
&nbsp;&nbsp;&nbsp;  employer: { type: mongoose.Types.ObjectId, ref: "Employer", required: true }, //Example: Google, Microsoft, ext \
&nbsp;&nbsp;&nbsp;  address: { type: mongoose.types.ObjectId, ref: "Location" }, \ \
&nbsp;&nbsp;&nbsp;  permanentAddress: { type: mongoose.types.ObjectId, ref: "Location" }, \ \
&nbsp;&nbsp;&nbsp;  careerPostings: { \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    internship: [{ type: mongoose.Types.ObjectId, ref: "Internship" }], \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    job: [{ type: mongoose.Types.ObjectId, ref: "Job" }], \
&nbsp;&nbsp;&nbsp;  }, \
&nbsp;&nbsp;&nbsp;  analytics:{ \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    accountCreated: { type: Date , default: Date.now}, \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    lastLogin: { type: Date , default: Date.now}, \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    lastModified: { type: Date , default: Date.now}, \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    status: {  \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      active: { type: Boolean , default: true}, \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      statusChangeDate: { type: Date , default: Date.now}, \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    }, \
&nbsp;&nbsp;&nbsp;  }, \
&nbsp;&nbsp;&nbsp;  permissions: { type: mongoose.Types.ObjectId, ref: "Permission" }, \
&nbsp;&nbsp;&nbsp;  preferences: { \
&nbsp;&nbsp;&nbsp;    notifications: { type: Boolean },//expand this later to time, email, phone, ext \
&nbsp;&nbsp;&nbsp;  }, \
} \

# Methods (/api/user/admin)
- `GET /:schoolAdminID/` - Gets admins information
- `GET /:schoolAdminID/preferences` Gets admins preferences
- `POST /` Creates admin profile(only allowable by admin) - maybe later allow faculty and staff to "request staff profile to be approved by admin?"
- `PATCH /:schoolAdminID/` Updates admin information (Admin)
- `PATCH /:schoolAdminID/preferences` - Updates admin preferences 
- `Delete /:schoolAdminID/` - Deletes staff