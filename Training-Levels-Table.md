A training level represents what stage in life/education a user has achieved. E.g. Med Student First Year, Physician, etc.

The columns are as follows:

**`id`**: An auto-incrementing integer field that serves as the primary key

**`created_on`**: A datetime field that records when the record was added to the table

**`name`**: A textual descriptor for the training level. E.g. Pre-Med, Resident, etc

**`partner_id`**: A foreign key to the [partners](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Partners-Table) table. This indicates the partner for which the training level is applicable. e.g. Resident only makes sense for Medicine and Attorney only makes sense for Law. This partner_id maps to the id column in the partners table.

**`email_text`**: The text sent to a user with this training level when they sign up for an opportunity
