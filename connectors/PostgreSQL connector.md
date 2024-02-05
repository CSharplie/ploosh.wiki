# Connection configuration
## Password mode
### Definiton
| Name          | Mandatory | Default    | Description |
|---------------|:---------:|:----------:|-------------|
| mode          | no        |  password  | Change the connection mode. Can be "password" or "connection_string". "connection_string" mode allow to use a custom connection string.
| hostname      | yes       |            | Target host name
| database      | yes       |            | Target database name
| username      | yes       |            | User name
| password      | yes       |            | User password
| port          | no        | 3306       | Port to use by the connection
| ssl_context   | No        | False      | Set True if the server require a secure transport

:warning: it's highly recommanded to use a [parameter](/Custom-parameters) to pass the password value

### Exemple
``` yaml
postgresql_exemple:
  type: postgresql
  hostname: ploosh.postgresql.database.azure.com
  database: SampleDB
  username: sa_ploosh
  password: $var.sa_ploosh_password 
  ssl_context: true
```

### Definiton
## Connection string mode
| Name              | Mandatory | Default                       | Description |
|-------------------|:---------:|:-----------------------------:|-------------|
| mode              | no        |  password                     | Use "connection_string" value to use custom connection_string
| connection_string | yes       |                               | Connection string use to acces in the database. Refer to [SQLAlchemy documentation](https://docs.sqlalchemy.org/en/20/dialects/postgresql.html) to get the accepted format

### Exemple
``` yaml
postgresql_exemple:
  type: postgresql
  mode: connection_string
  connection_string: "postgresql+pg8000://sa_ploosh:$var.sa_ploosh_password@ploosh.postgresql.database.azure.com/SampleDB"
```

# Test case configuration
## Definiton
| Name              | Mandatory | Default                       | Description |
|-------------------|:---------:|:-----------------------------:|-------------|
| connection        | yes       |                               | The connection to use 
| query             | yes       |                               | The query to execute to the database

## Exemple
``` yaml
Exemple PostgreSQL:
  source:
    connection: postgresql_exemple
    type: postgresql
    query: | 
        select * 
            from employees
            where hire_date < "2000-01-01"
  expected:
    type: csv
    path: data/employees_before_2000.csv
```