* The mysql inputs and observations can be either use localhost mysql or an in-memory database.
* A new database with the given name will be created at the start of each test. If the database already exists, it will be dropped and re-created.
* In order to create the tables, one can add the create table syntax as a part of the indirect mysql inputs. If you use hibernate, you can set the hibernate.hbm2ddl.auto property to auto create the entities.
* Following are the sample inputs and observations :- 


      {
          "name": "mysqlIndirectInput",
          "databaseName": "database_name",
          "ddlStatements": [
            "CREATE TABLE table1 (
            id bigint(20) NOT NULL AUTO_INCREMENT,
            column1 datetime DEFAULT NULL,
            column2 varchar(255) DEFAULT NULL,
            column3 varchar(255) DEFAULT NULL,
             PRIMARY KEY (id))"
           ],
           "tablesData": {},
           "connectionType": "LOCALHOST"
      }


      {
          "name": "mysqlObservation",
          "databaseName": "database_name",
          "connectionType": "LOCALHOST",
          "data": {
            "table1": [
              {
                "id": "1",
                "column1": "value1",
                "column2": "value2",
                "column3": "value3"
              }
            ]
          }
      }