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
* do not delete, rename, or change type of a column
* do not change primary key of a table
* obsolete a column by inserting (timestamp, table, column, user, reason) in a table
* delete obsolete columns older than 3 years

## about environments
* **Continuous Integration**. Developers and CI pipeline should share databases and external resources. When devs test new code in their laptop, any required change in resources will force to create a script and run it in the CI environment.
* **Testing**. It can perform read-only actions to production environments. Consider to have a script to initialize data in all tables and/or copy daily a small set of data from production (1-2 approved customers). The servers should be identical to production related to CPU cores, memory, and disk; the only difference should be the number of server instances.
* **Staging**. It should use same resources as production, your pre-release binaries are the only difference with production. Do not share this environment with other teams.
* **Production**. Deploy to a small datacenter, monitor, and slowly deploy to rest of production. It is ok if it takes 1-3 days to complete.

## about variable names
* item
* items (list, map, set)
* itemsCount
* itemsKeys
* itemsMax

## about testing
* unit tests are in-memory, pre-commit, and complete in less than 5 minutes.
* api tests make remote calls, pre-commit, and complete in less than 15 minutes.
* ui tests, post-commit, parallel testing, complete in less than 45 minutes, run every hour if there are new commits.

## about code reviews
* a junior dev and a senior dev should pair programming or pair code review until the quality of merge requests is consistently good.
* a complex pull request should be approved by 2 senior devs.
* only trusted senior devs should have permissions to merge code.
* it should not take more than 3 iterations in 5 days to merge the code.

## about services architecture
* One repo, build, test, release plan per L3 Management (Engineering, Product)
* One Core Team owning authentication, storage, messaging
* L3 Services should depend on production version of Core libraries and services, no dogfood of Core. Any interaction with other L3 should be through Core storage and messaging.
* L3 can have its own private storage, not shared with other L3
* High number of pre-commit tests (unit tests, api)
* Post-commit parallel tests complete in less than 45 minutes. Running every hour if there are new commits.
