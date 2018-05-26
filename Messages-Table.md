Announcements posted to the Message Board.

**`id`**: An auto-incrementing integer field that serves as the primary key

**`created_on`**: A datetime field that records when the record was added to the table

**`modified_on`**: When a message is modified, this datetime field is updated

**`user_id`**: A foreign key to the [`users`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Users-Table) table. Represents the user that created or last modified the message.

**`title`**: The title of the post

**`message`**: The body of the post
