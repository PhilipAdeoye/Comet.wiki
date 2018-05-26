Intrinsically connected to an opportunity record, an attendance record serves to indicate whether or not a volunteer actually showed up. The columns are as follows:

**`opportunity_id`**: A foreign key to the [`opportunities`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Opportunities-Table) table. Represents the opportunity record.

**`status`**: A boolean indicating whether or not the volunteer was present (1) or absent (0)