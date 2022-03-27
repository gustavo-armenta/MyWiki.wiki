## releases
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

## database schema
* do not create a new schema every release
* do not delete, rename, or change type of a column
* do not change primary key of a table
* obsolete a column by inserting (timestamp, user, table, column, reason) in a table. Delete obsolete columns with timestamp older than n years
* every row must have columns (id, timestamp, tombstone, user, request_id)
* On insert row, receiving same request_id should check if row data is identical then noop, otherwise fail
* On update row, submit as "update table set timestamp=new where id=x and timestamp=original". Check if updated rows greater than 0 then success else fail
* On delete row, submit as "update table set timestamp=new, tombstone=true where id=x and timestamp=original". Delete tombstone rows older than n years
* On success insert, update, delete. Send event to a topic. Subscribers can append row to a history database, trigger a denormalizer, etc. 

## feature flags
* a feature flag has name, creation_timestamp, state (boolean), state_timestamp
* its name should never change
* its a quick mitigation to temporary resolve a problem in production
* delete feature flags with state=disabled and state_timestamp older than 2 years

## services architecture
* One Core Team owning libraries and services for security, storage, messaging, metrics, telemetry
* One code repository, build, test, release plan per L3 Management (VP Engineering and Product)
* Services should depend on production version of Core libraries and services, no dog-food, and no integration of code between repositories
* Services communicate with external services using Core libraries and services, or calling public api of external services
* Services can share a private storage, not shared with other external services

## non-production environment
* There is one large stable non-production environment shared between all software engineers in the company
* Developers write and run local 1-3 services in their laptop attached to non-production
* Pre-commit pipelines creates an environment attached to non-production, deploy a subset of services, run tests, terminate environment
* Post-commit pipelines deploy a subset of services in pipeline environments attached to non-production

## testing
* unit tests are in-memory, pre-commit, and complete in less than 5 minutes
* api tests make remote calls, pre-commit, and complete in less than 15 minutes
* headless ui tests, pre-commit, and complete in less than 15 minutes
* ui tests, post-commit, parallel testing, complete in less than 45 minutes, run every hour if there are new commits
* manual tests, post-commit, unwanted technical debt

## code reviews
* a junior dev and a senior dev should pair programming or pair code review until the quality of merge requests is consistently good.
* a complex merge request should be approved by 2 senior devs.
* only trusted senior devs should have permissions to merge code.
* it should not take more than 3 iterations in 5 days to merge the code.

## variable names
* item
* items (list, map, set)
* itemsCount
* itemsKeys
* itemsMax
