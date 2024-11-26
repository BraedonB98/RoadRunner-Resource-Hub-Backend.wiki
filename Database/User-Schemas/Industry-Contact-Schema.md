# Object
```
{ \
  title: { type: String }, \
  qualifications: [{ type: mongoose.Types.ObjectId, ref: "Qualification" }], //Example: bachelors in accounting, CPA License, ext \
  industry: { type: mongoose.Types.ObjectId, ref: "Industry", required: true }, //Example:Construction, HealthCare,ext \
  employer: { type: mongoose.Types.ObjectId, ref: "Employer", required: true }, //Example: Google, Microsoft, ext \
  address: { type: mongoose.types.ObjectId, ref: "Location" }, \ \
  permanentAddress: { type: mongoose.types.ObjectId, ref: "Location" }, \ \
  careerPostings: { \
    internship: [{ type: mongoose.Types.ObjectId, ref: "Internship" }], \
    job: [{ type: mongoose.Types.ObjectId, ref: "Job" }], \
  }, \
  analytics:{ \
    accountCreated: { type: Date , default: Date.now}, \
    lastLogin: { type: Date , default: Date.now}, \
    lastModified: { type: Date , default: Date.now}, \
    status: {  \
      active: { type: Boolean , default: true}, \
      statusChangeDate: { type: Date , default: Date.now}, \
    }, \
  }, \
  permissions: { type: mongoose.Types.ObjectId, ref: "Permission" }, \
  preferences: { \
    notifications: { type: Boolean },//expand this later to time, email, phone, ext \
  }, \
} \
```

# Methods (/api/user/admin)
- `GET /:schoolAdminID/` - Gets admins information
- `GET /:schoolAdminID/preferences` Gets admins preferences
- `POST /` Creates admin profile(only allowable by admin) - maybe later allow faculty and staff to "request staff profile to be approved by admin?"
- `PATCH /:schoolAdminID/` Updates admin information (Admin)
- `PATCH /:schoolAdminID/preferences` - Updates admin preferences 
- `Delete /:schoolAdminID/` - Deletes staff