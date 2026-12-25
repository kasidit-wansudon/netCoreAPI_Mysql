# netCoreAPI_Mysql

A practice project from March 2023: a first ASP.NET Core Web API that reads and writes a `students` table in MySQL. It is not maintained.

**Do not put it online.** The SQL is built by joining strings, so it is open to SQL injection, and there is no login.

## Run

Needs MySQL or MariaDB on `localhost` and the .NET SDK. The project targets .NET 7, which is out of support; it also builds with the .NET 8 SDK.

```bash
mysql -u root -e "CREATE DATABASE testdb"
mysql -u root testdb < testdb.sql
cd netCoreAPI
dotnet run --launch-profile http
```

With only a newer .NET runtime installed, set `DOTNET_ROLL_FORWARD=Major` first. Swagger opens at http://localhost:5001/swagger.

The connection (user `root`, no password, database `testdb`) is written in `netCoreAPI/Controllers/StudentController.cs`.

| Method | Path | What it does |
|---|---|---|
| GET | `/api` | all students |
| GET | `/api/{id}` | one student |
| POST | `/api` | add a student |
| PUT | `/api/{id}` | change a student |
| DELETE | `/api/{id}` | delete a student |

There are no tests.
