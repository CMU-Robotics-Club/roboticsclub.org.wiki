Required
---------
1. python3.4
2. MySQL Server
3. git
4. pip(3.4)

Installation
---------
1. `git clone https://github.com/CMU-Robotics-Club/RCCentrum`
2. Create file crm/settings.py and override 'databases' to the correct database, username, and password and 'SECRET_KEY'
3. `./manage.py migrate`
4. `./manage.py runserver`
5. go to localhost:8000/

