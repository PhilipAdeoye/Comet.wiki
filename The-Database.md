The database is a MySQL database with the following tables:

1. [Users](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Users-Table)
2. [Opportunities](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Opportunities-Table)
3. [Abilities](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Abilities-Table)
4. [Training Levels](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Training-Levels-Table)
5. [Roles](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Roles-Table)
6. [Locations](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Locations-Table)
7. [Partners](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Partners-Table)
8. [Message Board](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Messages-Table)
9. [Emails](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Emails-Table)
10. [Attendance](https://github.com/PhilipAdeoye/volunteer_clinic_platform/wiki/Attendance-Table)

While it would be awfully nice to have an entity relation diagram to visually describe the database, experience tells that the overhead needed to keep the diagram up to date without an automated tool will make it obsolete pretty quickly.

NOTE: Foreign keys are used in this database but are not implemented as constraints. So be careful when making changes i.e. deleting rows