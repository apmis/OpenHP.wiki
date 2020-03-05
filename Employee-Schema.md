 employees = new Schema({
      *   facilityId: { type: Schema.Types.ObjectId, required: true },
*         personId: { type: Schema.Types.ObjectId, ref: 'person', required: true },
*         employeeIdNo: { type: String, required: false },
*         departmentId: { type: String, required: true },
*         minorLocationId: { type: String, required: true },
*         primaryContactPhoneNo: { type: String, required: false },
*         officialEmailAddress: { type: String, required: false },
*         professionId: { type: String, required: true },
*         caderId: { type: String, required: false },
*         isActive: { type: Boolean, 'default': true },
*         units: [{ type: String, require: false }],
*         documentationAuthorizationCode: documentationAuthorizationSchema
*     }, { timestamps: true });