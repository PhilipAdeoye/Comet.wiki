The details of each user are stored in this table. Users can be volunteers or admins, and only registered users are able to use the site. The columns are as follows:

**`id`**: An auto-incrementing integer field that serves as the primary key

**`created_on`**: A datetime field that records when the user record was added to the table

**`modified_on`**: When a user's details are modified, this datetime field is updated

**`email`**: The email that the user created their account with. It is also used to contact the user when they sign up for an available opportunity, cancel a scheduled opportunity, or are scheduled/unscheduled by an admin.

**`password`**: A varchar field that contains the user's hashed and salted password (using [PHP password_hash](http://php.net/manual/en/function.password-hash.php))

**`admin`**: A boolean field that indicates if the user is an admin (1) or not (0)

**`last_name`**: The user's last name - assuming they have one

**`first_name`**: The user's first name - also assuming they have one

**`training_level_id`**: A foreign key to the [`training_levels`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Training-Levels-Table) table. This generally indicates a user's level of expertise - whether they're a med student, a physician, a dentist, etc. This training_level_id maps to the `id` column in the training_levels table.

**`partner_id`**: A foreign key to the [`partners`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Partners-Table) table. This indicates the user's affiliation, e.g, belonging to the IU School of Medicine, etc. This partner_id maps to the `id` column in the partners table.

**`preferred_location_id`**: A foreign key to the [`locations`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Locations-Table) table. This indicates the clinic the user volunteers at. It's also used to limit non-admins to only seeing opportunities at their location.

**`estimated_graduation_year`**: A four digit number representing the year the user plans to graduate in or graduated in. 

**`phone_number`**: The user's phone number

**`pager_number`**: The user's pager number, if they have one

**`interpreter`**: A boolean indicating if the user is a Spanish interpreter

**`available_to_serve`**: A boolean indicating if the user is available to volunteer for available opportunities. 

**`password_expires_on`**: A datetime after which the user would need to change their existing password in order to continue using the site. It's default value for every new record is sometime in December 3100.

**`temporary_auth_token`**: When a user is unable to log in and requests to change their password, a unique id (generated using [PHP's uniqid](http://php.net/manual/en/function.uniqid.php)) is sent to the user in an email; it is also stored here.

**`temporary_auth_token_expires_on`**: A datetime beyond which the `temporary_auth_token` is no longer valid. It puts the temporary in the auth token.

**`has_confirmed_existing_data`**: A boolean indicating if the user has confirmed the veracity of pre-existing data about them. When set to `false`, immediately after a user logs in, they would be presented with a dialog asking them to confirm their data.

**`has_accepted_media_release_form`**: A nullable boolean indicating if the user has responded to the media release form. `1` means they accepted it, `0` means they rejected it, and `NULL` means they have not responded to it yet.

**`accepted_media_release_form_on`**: A date field that captures when the user responded to the media release form