Preset emails that get sent out to users when certain actions occur. An email could be sent out when a user signs up for an opportunity, registers for an account, or changes their password, etc.

**`id`**: An auto-incrementing integer field that serves as the primary key

**`name`**: The name of the email

**`description`**: A textual description of why the email is sent

**`subject`**: The email's subject line.

**`message`**: The template for the body. Placeholders like @{first_name} are used and are substituted with specific data when the email is sent out to users.

**`placeholders`**: A comma-separated list of all the placeholders used in the `message`.