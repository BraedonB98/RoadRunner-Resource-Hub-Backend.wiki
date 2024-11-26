# Object
{  \
  schoolStaffID: { type: String , required: true}, \
  birthdate: { type: Date }, \
  address: { type: mongoose.types.ObjectId, ref: "Location" }, \
  permanentAddress: { type: mongoose.types.ObjectId, ref: "Location" }, \
  advisorFor: [{ type: mongoose.Types.ObjectId, ref: "Student" }], \
  universityStructure:{ \
    schools: [{ type: mongoose.Types.ObjectId, ref: "School" }], \
    department: [{ type: mongoose.Types.ObjectId, ref: "Department" }], \
    title: [{ type: String }], \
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
    status: { \
      active: { type: Boolean , default: true}, \
      statusChangeDate: { type: Date , default: Date.now}, \
    }, \
  }, \
  permissions: { type: mongoose.Types.ObjectId, ref: "Permission" }, \
  dashboard: { \
    resources: [{ type: mongoose.Types.ObjectId, ref: "Resource" }], \
    events: [{ type: mongoose.Types.ObjectId, ref: "Event" }], \
    announcements: [{ type: mongoose.Types.ObjectId, ref: "Announcement" }], \
  }, \
  preferences: { \
    notifications: { type: Boolean },//expand this later to time, email, phone, ext \
  }, \
}  \
\
# Methods (/api/user/staff)
- `GET /:schoolStaffID/` - Gets staffs information
- `GET /:schoolStaffID/preferences` Gets staffs preferences
- `POST /` Creates staff profile(only allowable by admin) - maybe later allow faculty and staff to "request staff profile to be approved by admin?"
- `PATCH /:schoolStaffID/` Updates Staff information (Admin, This.staff)
- `PATCH /:schoolStaffID/preferences` - Updates staffs preferences 
- `Delete /:schoolStaffID/` - Deletes staff(or changes status to inactive or terminated)