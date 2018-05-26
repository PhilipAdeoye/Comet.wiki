To better understand abilities, a few helpful facts are in order: 

1. A user represents a person. 
2. A training level represents what stage in life/education that person has reached.
3. An opportunity needs a person who can play a particular role.
4. An ability lets us know if people at a training level are qualified to play the role.

In other words, abilities help us filter out people who may not be qualified to volunteer for a role. For instance, a person whose training level is a first year med student should not be able to volunteer to serve in the role of a Clinic Manager.

The columns are as follows:

**`id`**: An auto-incrementing integer field that serves as the primary key

**`role_id`**: A foreign key to the [`roles`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Roles-Table) table.

**`training_level_id`**: A foreign key to the [`training_levels`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Training-Levels-Table) table.

Running a query like `SELECT training_level_id FROM abilities WHERE role_id = 3` will reveal all the training levels that are able to perform role 3.