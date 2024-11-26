# Object 
{ \
  schoolAdminID: { type: String , required: true}, \
  birthdate: { type: Date }, \
  address: { type: mongoose.types.ObjectId, ref: "Location" },  \
  permanentAddress: { type: mongoose.types.ObjectId, ref: "Location" },  \
  universityStructure:{ \
    school: { type: mongoose.Types.ObjectId, ref: "School" }, \
    department: { type: mongoose.Types.ObjectId, ref: "Department" }, \
    title: { type: String }, \
  }, \
  engagementPostings: { \
    careerFair: [{ type: mongoose.Types.ObjectId, ref: "CareerFair" }], \
    internship: [{ type: mongoose.Types.ObjectId, ref: "Internship" }], \
    event: [{ type: mongoose.Types.ObjectId, ref: "Event" }], \
    resource: [{ type: mongoose.Types.ObjectId, ref: "Resource" }], \
  }, \
  analytics:{ \
    accountCreated: { type: Date , default: Date.now}, \
    lastLogin: { type: Date , default: Date.now}, \
    lastModified: { type: Date , default: Date.now}, \
    status: {  \
      active: { type: Boolean , default: true}, \
      statusChangeDate: { type: Date , default: Date.now}, \
    },  \
  }, \
  permissions: [{ type: mongoose.Types.ObjectId, ref: "Permission" }], \
  dashboard: { \
    resources: [{ type: mongoose.Types.ObjectId, ref: "Resource" }], \
    events: [{ type: mongoose.Types.ObjectId, ref: "Event" }], \
    announcements: [{ type: mongoose.Types.ObjectId, ref: "Announcement" }], \
  }, \
  preferences: { \
    notifications: { type: Boolean },//expand this later to time, email, phone, ext \
  }, \
} \

# Methods (/api/user/admin)
- `GET /:schoolAdminID/` - Gets admins information
- `GET /:schoolAdminID/preferences` Gets admins preferences
- `POST /` Creates admin profile(only allowable by admin) - maybe later allow faculty and staff to "request staff profile to be approved by admin?"
- `PATCH /:schoolAdminID/` Updates admin information (Admin)
- `PATCH /:schoolAdminID/preferences` - Updates admin preferences 
- `Delete /:schoolAdminID/` - Deletes staff