An opportunity at a certain location, date and time for a user to volunteer to serve in a particular role is what the entire application exists to support. That was a mouthful, but the columns are as follows:

**`id`**: An auto-incrementing integer field that serves as the primary key

**`date`**: A date field representing the day of the event

**`start_time`**: When the event starts

**`end_time`**: When the event ends

**`role_id`**: A foreign key to the [`roles`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Roles-Table) table. This indicates the role that needs to be filled, e.g, Front Desk Receptionist, Interpreter, etc. This column maps to the `id` column on the roles table.

**`location_id`**: A foreign key to the [`locations`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Locations-Table) table. This indicates the physical location where the event will take place. This column maps to the `id` column on the locations table.

**`user_id`**: A foreign key to the [`users`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Users-Table) table. When no user is signed up for the opportunity, the value is NULL.