Comet makes use of several scheduled jobs to notify users as well as perform maintenance tasks.

To add, maintain, or delete a scheduled task, you need to:

SSH into the server. You can use PuTTY (just google it) if on Windows. Mac or Linux users might be able to user Terminal, but don't quote me on that.

NOTE: Cron jobs, at least on linux servers are specific to individual users, so if the site is already hosted, chances are the jobs have already been created under another user's `crontab`.

You can access your crontab by using `crontab -e`

Before I get carried away trying to convey the nuances of using `vi` to edit the crontab or the cron format itself, here's an article to take care of that. [Writing Cron Job in CodeIgniter](http://glennstovall.com/writing-cron-job-in-codeigniter/)

## Scheduled Jobs
`path_to_php` references the path to the php binary. You can find this out by using `which php`. e.g. `/opt/rh/php54/root/usr/bin/php`.

`path_to_index` references the full path to the site's index.php file. e.g `/var/www/iusoc/html/index.php`.

`cron` is the name of the controller. What follows `cron` is the name of the method.

1. `15 8 * * * path_to_php -f path_to_index cron trigger_next_day_reminder`. Each day at 08:15, checks to see if there are any opportunities happening the next day and sends out an email to all the signed up volunteers.

2. `15 18 1 1 * path_to_php -f path_to_index cron trigger_reset_users_for_new_semester` 

3. `15 18 4 7 * path_to_php -f path_to_index cron trigger_reset_users_for_new_semester`. 2 and 3 force users to update their account details twice a year. Once between the Fall and Spring semesters (Jan 1) and another time in the summer (Jul 4).
