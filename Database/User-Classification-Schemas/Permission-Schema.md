# Object
<pre>
{  
  permissionName: { type: String , required: true}, //name of the permission
  permissionDescription: { type: String }, //what the permission allows
  permissionCategory: { type: String }, //academic, department, administrative, etc
  permissionType: { type: String }, //read, write, delete, edit, admin
  permissionLevel: { type: Number },
  permissionValue: { type: Number }, 
  permissionStatus: { type: Boolean },//valid, invalid, pending(can request permission from admin)
  permissionCreated: { type: Date , default: Date.now},
  permissionUpdated: { type: Date , default: Date.now},
  users: [{ type: mongoose.Types.ObjectId, ref: "<a href="https://github.com/BraedonB98/RoadRunner-Resource-Hub-Backend/wiki/User-Schema" title="User-Schema">User</a>" }],
}
</pre>
# Methods(/path)
- `GET /path - Method description`