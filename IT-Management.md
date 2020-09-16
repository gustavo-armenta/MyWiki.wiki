## about releases
9 releases per calendar year should be enough
1. First Monday of February
2. First Monday of March
3. First Monday of April
4. First Monday of May
5. First Monday of June
6. Monday after July 4
7. First Monday of August
8. Monday after September 3
9. First Monday of October
* if the deployment fails and it is rollback, you can try again the next week. If it fails again then you have to wait for the next month release (and probably provide a good explanation for the bad quality).

## about database schema
* do not create a new schema every release
* do not delete a column
* do not rename a column
* do not change type of a column
* when a column is not needed anymore, annotate it with obsolete, describe reason and timestamp it
* delete obsolete objects after 3 years
* do not change primary key of a table

## about environments
* **Continuous Integration**. Developers and CI pipeline should share databases and resources. This way, every bad decision at development time will break CI and you will correct it very quick.
* **Testing**. It can perform read-only actions to production environments. Consider to have a script to initialize data in all tables and/or copy daily a small set of data from production (1-2 approved customers). The servers should be identical to production related to CPU cores, memory, and disk; the only difference should be the number of server instances.
* **Staging**. It should use same resources as production, your pre-release binaries are the only difference with production. Do not share this environment with other teams.
* **Production**. Deploy to a small datacenter, monitor, and slowly deploy to rest of production. It is ok if it takes 1-3 days to complete.

## about code reviews
* pair a junior and a senior dev to do face to face code reviews. They should review design and coding guidelines before creating the initial Pull Request.
* a complex pull request should be approved by 2 senior devs.
* only trusted senior devs should have permissions to merge code.
* it should not take more than 3 iterations to merge the code.

## about variable names
* item
* items (list, map, etc)
* itemsCount
* itemsKeys
* date
* dateMax