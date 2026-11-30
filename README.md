# SpringBootPractical

Spring Boot student management application using Java 21, Spring Data JPA, and
MySQL.

## Run locally

Create a MySQL database named `studentdb`, then set the database and HTTP Basic
passwords in PowerShell:

```powershell
$env:DB_PASSWORD = "your-mysql-password"
$env:APP_SECURITY_PASSWORD = "choose-a-password"
.\mvnw.cmd spring-boot:run
```

The database URL defaults to `jdbc:mysql://localhost:3306/studentdb`. The
application uses `root` as the database username and `admin` as the HTTP Basic
username. Configure different credentials through `spring.datasource.username`
and `spring.security.user.name` if needed.

Run tests with:

```powershell
.\mvnw.cmd test
```
