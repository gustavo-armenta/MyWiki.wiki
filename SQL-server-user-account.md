```
USE master
CREATE LOGIN microsoft WITH PASSWORD = 'Support2!'
CREATE USER microsoft FOR LOGIN microsoft
USE DellTransactionalStorage
CREATE USER microsoft FOR LOGIN microsoft
sp_addrolemember 'db_datareader', 'microsoft'

```