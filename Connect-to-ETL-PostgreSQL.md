## Connect to ETL PostgreSQL Server 

_note: (You can avoid steps 1-4 by using [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) but I'm not entirely sure [how to configure it](https://www.akadia.com/services/ssh_putty.html)!)_

1. Download `git` for Windows: https://git-scm.com/download/win

2. Install, and make sure to install "Git Bash".

3. Open git bash shell.

4. Type this command: 

`ssh -L 5433:localhost:5432 <user>@<host>`

This command forwards port *5432* from the ETL server to port *5433* on your local machine.

## Connect with ArcMap/ArcCatalog:

After following the above,

1. Create a new database connection like so:

- Database Platform: `PostgreSQL`
- Instance: `localhost, 5433`
- Authentication Type: Database authentication
- User: <user>
- Password: <password>
- Database: `etl`