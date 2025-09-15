# Gestione Scuderia
Personal project by Matteo Morello for the Object-Oriented Programming and Software Engineering course at the University of Pavia.
## Goal
The software must be a tool capable of helping a Formula 1 team’s staff manage available resources during a race weekend. The staff is divided into several roles, including mechanics, strategists, and warehouse staff.
## Technology
- [MySQL Java Connector](https://github.com/mysql/mysql-connector-j)
- [JUnit5](https://junit.org/junit5/)
## Set Up
To build the GestioneScuderia app, you need [Eclipse IDE](https://www.eclipse.org/).
## Clone repository
```markdown
git clone https://github.com/IngSW-unipv/Progetto-S24.git GestioneScuderia
```
## Database creation
Using a MySQL client, run the two scripts in the db_scripts folder in order; they will create all the necessary tables and populate them with demo dat

- ```CREATEDATABASE.sql```
- ```ADDDATA.sql```
## Creating the properties
The software will read from the files where the properties are specified, which must be created manually in a source directory at the root of the project named ```properties```.


#### Database
In the file named ```properties``` the following properties are specified:
```markdown
DBDRIVER = com.mysql.cj.jdbc.Driver
DBURL = jdbc:mysql://localhost:<port>/database_scuderia?user=<user>&password=<pwd>
```
respectively:
- `<port>`: the port to connect to
- `<user>`: the username
- `<pwd>`: the user’s password

## Project folder structure
```markdown
GestioneScuderia  
│  
├── src  
│  
├── properties  
│   ├── properties
│
├── db_scripts  
│   ├── CREATEDATABASE
│   ├── ADDDATA
│ 
├── test
│  
└── [...]
