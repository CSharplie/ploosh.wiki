# Connection configuration
## Definiton
| Name                     | Mandatory | Default    | Description |
|--------------------------|:---------:|:----------:|-------------|
| account_identifier       | yes       |            | Account identifier of snowflake instence
| username                 | yes       |            | User name
| password                 | yes       |            | User password
| database                 | no        | null       | Target database name
| schema                   | no        | null       | Target schema name
| warehouse                | no        | null       | Target wharehouse name
| role                     | no        | null       | Target role name

:warning: it's highly recommanded to use a [parameter](/Custom-parameters) to pass the password value

## Exemple
``` yaml
snowflake_exemple:
  type: snowflake
  account_identifier: bjpwtqg-kt67582
  schema: PUBLIC
  warehouse: SF_TUTS_WH
  database: SF_TUTS
  username: pixel
  password: $var.snowflake_password_db
```

# Test case configuration
## Definiton
| Name              | Mandatory | Default                       | Description |
|-------------------|:---------:|:-----------------------------:|-------------|
| connection        | yes       |                               | The connection to use 
| query             | yes       |                               | The query to execute to the database

## Exemple
``` yaml
Exemple Snowflake:
  source:
    connection: snowflake_exemple
    type: snowflake
    query: | 
        select * 
            from RH.employees
            where hire_date < '2000-01-01'
  expected:
    type: csv
    path: data/employees_before_2000.csv
```