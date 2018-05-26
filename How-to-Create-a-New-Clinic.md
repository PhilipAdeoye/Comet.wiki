The following is a script to help you set up an installation of this site.

This assumes that you have already set up an Apache server running PHP, know how to access that server, know how to transfer files to it, how to configure it etc, as well as have an empty MySQL database ready.

1. To create all the tables used by the site, run the [`vcp_db.sql`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/blob/master/vcp_db.sql) script on your empty database.

1. Run the SQL script in [`create_placeholder_entities.sql`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/blob/master/create_placeholder_entities.sql) to lay the groundwork for creating the first user. This script creates a placeholder `location`, `partner`, and `training_level`. These will come in handy later.

1. Run the SQL script in [`setup_system_sent_emails.sql`](https://github.com/PhilipAdeoye/volunteer_clinic_platform/blob/master/setup_system_sent_emails.sql) to set up the automated emails table.

1. Download a zip file of the master branch

1. Unzip the file and transfer the contents to the server.

1. Follow the [First Time Deployment](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Deploying-to-a-public-server#first-time-deployment) section of the [Deployment Guidelines](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Deploying-to-a-public-server) 

1. [Schedule the Cron jobs](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Scheduled-Jobs-(Cron-Jobs)) that send emails and do other nice things.

1. Use the site and Register in order to create the first user. The placeholder location, partner, and training level you created earlier will come in handy here. You won't be an admin just yet, but we'll fix that next.

1. Via your database admin software, edit your newly created user in the [`users` table](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Users-Table) and make them an admin. You'll need this later to make your contact at the clinic an admin once they register since only admins can make other admins.

1. Logout of the site and log back in with the credentials you created. Now you should see the admin interface.

That's it!