---
description: Recent Sync Server releases
---

# Changelog

Docker images use versions in the format "YYYY-MM-DD".
Pull the latest image using `docker pull objectboxio/sync-server-trial`.

2026-12-20: MongoDB Connector, cluster and Admin fixes
------------------------------------------------------
ObjectBox version: 6.0.0-rc2-2026-12-20

* MongoDB Connector: fixed syncing to MongoDB being temporary stuck after the Sync Server was killed
  (e.g. `docker rm -f`) while it was writing to MongoDB.
  Note: Atlas Free and Flex clusters do not support the underlying MongoDB command used for it (`killSessions`).
* MongoDB Connector: with strict conversions, a value that could not be converted stopped the MongoDB Connector.
  Now the change is reported as an error and skipped, like other failing changes.
* MongoDB Connector: values of properties with the external types MongoId, MongoBinary, MongoTimestamp and JavaScript
  were synced from MongoDB, but each value logged "Ignoring BSON element: Unsupported external property type".
  With strict conversions, such changes failed.
* MongoDB Connector: fixed flex properties with values of types without a mapping yet: now synced as null.
* Schema updates: if the model has a to-one relation (a relation property), the previous schema version was always
  disabled for clients, also if the new model is compatible. Clients still using the previous model were thus
  rejected at login until that schema version was enabled again in the Admin.
* Schema updates: if a model update added a property along with its index, values that objects already had for
  that property were not indexed, so queries using the index did not find them (e.g. objects synced from clients
  using the newer model). Note: this applies to model updates from this version on; it does not repair existing indexes.
* Prometheus metrics: new `obx_txs_skipped` and `obx_skip_tx_sent` for TXs that sync filters skipped for clients
  (each with the types `historic` and `new`).
* Prometheus metrics: `obx_login_successes` and the specific login failures of `obx_client_failures`
  (`login_user_bad_credentials`, `login_auth_unavailable`, `login_user_no_permission`) were always 0.
* Admin: on the log events page, paging to newer events works again (it always said that there are no newer events).
* Admin: the "Client Schemas" tab does not list a client login for each server start anymore.
* Cluster info (Admin): the number of messages received from a peer showed the number of sent messages.

Upgrade notes: no special actions required.

2026-12-17: MongoDB change stream reset
---------------------------------------
ObjectBox version: 6.0.0-rc2-2026-12-17

* MongoDB Connector: if the change stream position is not in MongoDB's oplog anymore
  (e.g. the Sync Server was offline for too long), this is now reported on Admin's MongoDB Connector page.
  The new action "Reset change stream" is an alternative to a full sync if MongoDB is not the leading system.
  Note: when resetting, any changes from MongoDB missed in between are skipped(!), i.e. never synced to ObjectBox.
* Admin: added Sync stats charts for queue lengths and tasks to give insights into internal processing.
* Admin: the MongoDB Connector page shows the last error in full (it was cut off after one line).

Upgrade notes: no special actions required.

2026-12-16: MongoDB change stream hotfix
----------------------------------------
ObjectBox version: 6.0.0-rc2-2026-12-16

* MongoDB Connector: hotfix for a MongoDB Atlas change affecting the change stream from MongoDB,
  seen in MongoDB Atlas since around December 11th/15th, 2026.
  This fixes redundant "echo changes":
  each change synced to MongoDB was applied to ObjectBox again and sent to all Sync clients,
  and it could overwrite a more recent change.
* MongoDB Connector: improved change tracking resulting in quicker "catch up" when restarting

Upgrade notes: no special actions required.

Downgrading is not recommended: older versions do not recognize the changes written to MongoDB by this version,
so the most recent ones may be applied to ObjectBox again after a downgrade.

2026-12-07: Mesh Sync with sync filters
---------------------------------------
ObjectBox version: 6.0.0-rc2-2026-12-07

* Mesh Sync: fixed forwarding changes from the server into the mesh if the server uses sync filters.
* Mesh Sync: with sync filters, a mesh peer catching up after being offline also forwards changes into the mesh
  that the server received within the last hour.
* Sync filters: fixed the "up to date" state sent to clients.
* JSON models: accept the HNSW (vector index) parameters added for 6.0, e.g. quantization.
  Uploading such a model (schema) was rejected before.
* Vector properties (HNSW index): improved caching across transactions, e.g. for faster indexing of synced vectors
* MongoDB full sync: fixed occasional delays of up to 20 seconds when starting to export a collection
* MongoDB driver and other dependencies updated

Upgrade notes: no special actions required. The Mesh Sync fixes are server-side only; clients do not need an update.

2026-10-17: MongoDB field-based updates
---------------------------------------
ObjectBox version: 6.0.0-beta-2026-10-17

* MongoDB Connector: updates from MongoDB now apply only the changed fields to existing ObjectBox objects.
  This fixes a race that could revert recent ObjectBox changes, e.g., remove a to-many relation just added by a client,
  if another writer (e.g., a trigger) updated the same document in MongoDB (much more likely since version 2026-08-26).
  An update with a higher sync precedence than the existing object still applies the whole document,
  except for its unchanged to-many relations.
* MongoDB Connector: a change from MongoDB that loses against the existing object via sync precedence
  does not update the object's to-many relations anymore
* MongoDB Connector: tested with MongoDB 9.0
* MongoDB driver updated

Upgrade notes: no special actions required

2026-10-07: Resync
------------------
ObjectBox version: 6.0.0-beta-2026-10-07

* New Sync protocol V12 introduces "resync" for special cases that required a "full sync" before:
  clients reconcile their data with the server without resetting it; the server sends only the differences.
* Changed sync filters let V12 clients resync instead of resetting their data and doing a full sync
* Client filter variable changes: V12 clients reconnect with the new variables (resync, see above);
  older clients (protocol V9-V11) get a "full sync required" response for any change
* Admin and Prometheus: separate "resync" statistics count from "full sync"

Upgrade notes: Resync requires clients supporting Sync protocol V12 (older clients are still supported)

2026-08-31: MongoDB Statistics page
-----------------------------------
ObjectBox version: 6.0.0-beta-2026-08-27

* Admin: the new MongoDB Connector statistics charts from the previous version moved to its own
  ["Statistics"](../mongodb-sync-connector/mongodb-statistics.md) page
* Admin: byte charts scale to KB/MB/GB (1000-based)
* Admin: MongoDB more precise ping time and ping fixes
* Admin: Sync Statistics adds a new "Put Conflicts" chart to illustrate conflict resolutions (by precedence vs. clock)
* Admin: minor statistics/graph fixes

Upgrade notes: no special actions required

2026-08-26: MongoDB Connector improvements
------------------------------------------
ObjectBox version: 6.0.0-beta-2026-08-26

* Sync precedence and clock is now considered when syncing to MongoDB.
  I.e., an existing higher priority document is not overwritten in MongoDB when it has higher precedence/clock values.
* Changes from MongoDB are now applied to ObjectBox in batches:
  much higher throughput for bursts of changes and fewer transactions for Sync clients to process.
  New metrics: `obx_mongodb_change_batches` and `obx_mongodb_change_stream_reader_running`.
* Admin: the MongoDB Connector page was significantly extended:
  * New charts with connector statistics like the Sync Statistics page (second/minute/hour/day, auto-update)
  * New stats to help monitor the connector's performance and health
* Fix auto-update of sync stats graphs (regression in version 2026-07-14)
* MongoDB driver updated; our patch introduced in 2026-06-24 is not required anymore

Upgrade notes: no special actions required

2026-07-19: Sync push performance at peak load
----------------------------------------------
ObjectBox version: 6.0.0-beta-2026-07-19

* Fixed a contention issue that slowed down sending updates to clients at peak times:
  sync filtering throughput better scales with the worker count (~3x faster in a 40-worker benchmark).

Upgrade notes: no special actions required

2026-07-14: Mesh Sync server support (beta)
-------------------------------------------
ObjectBox version: 6.0.0-beta-2026-07-13

* Mesh Sync (beta): ObjectBox Sync clients can now sync with each other in a P2P mesh network,
  even while they have no connection to the Sync Server.
* The server now bridges into P2P meshes, i.e.,
  mesh peers (Sync clients) with a server connection relay data bi-directionally (from and to the mesh):
  * Changes made on devices without a server connection still reach the server via a connected peer.
  * Changes from the server (e.g. from other Sync clients or MongoDB) are also forwarded into the mesh.
    A mesh peer connected to the server distributes them to peers without a server connection.
* Introduced Sync protocol V11: mesh clients identify themselves at login,
  and relayed transactions carry their source peer so the server can track the origin of the data.
* Admin: modernized user interface based on Vue.js 3 and Material Design 3

Upgrade notes:

* Mesh Sync requires mesh-enabled clients of version 6.0.0-beta or later (Sync protocol V11).
* This is a beta version to test and stabilize the mesh feature and the new Admin UI.
  It's not intended for production use as the mesh-related protocol changes may still evolve.
* Older clients are still fully supported (except the new mesh sync functionality).

2026-07-10: MongoDB: 16 MB document size limit
----------------------------------------------
ObjectBox version: 5.3.2-next-2026-07-10

* MongoDB: property values (strings and vectors) that are too large for MongoDB are now skipped,
  so that syncing to MongoDB can continue with the remaining values of the object.
  Before, an oversized property value stopped the sync to MongoDB permanently
  ("Document ... is too large for the cluster"), as MongoDB rejects documents over its 16 MB size limit.
  A skipped property value is reported as an error log event including the type, object ID, and property name.
* New MongoDB config option `maxPropertySizeToMongoDb` to adjust the maximum property value size in bytes;
  the default is 16 MB minus 1 KB (16776192); 0 disables the check (restoring the former behavior).
  Note: on updates, a skipped property keeps its previously synced value in the MongoDB document (if any).
* New MongoDB config option `skipOversizedDocumentsToMongoDb` (default: false):
  if enabled, documents that are still over MongoDB's 16 MB limit (e.g. multiple large property values)
  are skipped (and reported as an error log event) instead of stopping the sync to MongoDB.

Upgrade notes: none

2026-07-07: MongoDB retry improvements
--------------------------------------
ObjectBox version: 5.3.2-next-2026-07-07

* MongoDB: Improved retry logic for applying changes to MongoDB
  * Detection of transient errors resulting in higher retry counts: 20 retries are done before tracking an error
  * Added growing delays between retries
* MongoDB: fixed empty string handling from MongoDB to ObjectBox flex properties
* Updated MongoDB driver; still including the unofficial hotfix (see 2026-06-24)

Upgrade notes: none

2026-06-24: Hotfix for MongoDB driver assert
--------------------------------------------
ObjectBox version: 5.3.2-next-2026-06-24

* Hotfix for [MongoDB driver issue CDRIVER-6354](https://jira.mongodb.org/browse/CDRIVER-6354):
  In case you are seeing "bson_steal(): assertion failed: dst" aborts, try this version.

Upgrade notes:

* Only use this version if you are affected by the mentioned issue.                             
  Note that this is contains an unofficial hotfix of the MongoDB driver,                        
  which will be replaced with an official fix once the MongoDB driver team releases a fix.

2026-06-12: MongoDB: null handling, change stream recovery
----------------------------------------------------------
ObjectBox version: 5.3.2-next-2026-06-11

* Syncing objects to MongoDB now writes null (absent) ObjectBox property values as explicit null values.
  This ensures that values which became null in ObjectBox also clear the corresponding values in MongoDB documents.
* New MongoDB config option `omitNullValuesToMongoDb` to restore the former behavior of omitting null values
  (documents keep previous values for properties that became null in ObjectBox).
* MongoDB connector: improve recovery of the change stream after errors
* New Prometheus metrics for monitoring the change stream:
  `obx_mongodb_change_stream_open` (gauge; 1 if the change stream is currently open) and
  `obx_mongodb_change_stream_opens` (counter; a value > 1 means the stream was reopened, e.g. after errors).
* MongoDB connector: a failing user-requested full sync no longer stops the MongoDB connector
  (the error is logged and the full sync can be requested again).

Upgrade notes:

* If you rely on null values being absent in MongoDB documents,
  enable the new `omitNullValuesToMongoDb` option in the `mongoDb` section of the JSON config.
* Consider alerting on the new `obx_mongodb_change_stream_open` gauge (e.g. closed for more than a few minutes).

2026-06-10: Add MongoDB metrics to Prometheus
---------------------------------------------
ObjectBox version: 5.3.2-next-2026-06-10

* The Prometheus metrics endpoint now lets you monitor MongoDB connector metrics
* Update MongoDB driver

Upgrade notes: no special actions required

2026-04-28: Performance and Fixes
---------------------------------
ObjectBox version: 5.3.1-next-2026-04-28

* Performance improvements for sync filtering when catching up history
* Fixed a corner case with "unique replace on conflict" and absent sync clock value
* Internal fixes and improvements

Upgrade notes: no special actions required

2026-04-17: Client schema validation, part 2
--------------------------------------------
ObjectBox version: 5.3.1-next-2026-04-17

* Clients with older schema versions now only get objects of types known to them (new types are filtered out).
* The new `clientSchemaValidation` JSON config object replaces the `disableClientSchemaValidation` flag.
  The default is back to non-strict and now allows configuring a default schema version for "unknown" clients.
* Admin: added the "Client Schema" tab to the Schema Versions page.
  This gives you an overview over all schema versions used by clients with usage counts.
* Admin: Schema Version UI improvements
  * View or download the data model JSON of schema versions
  * Checkbox to enable the schema version for clients
  * Added Model Size column
  * Compact timestamps with relative time on hover
  * Changed displayed hashes to match client hashes
* Creating a new schema version now triggers a log event (of type "Important")

Upgrade notes:

* If you used `disableClientSchemaValidation` in the config JSON, remove the flag as it is no longer needed.
* Watch the "Client Schema" tab on the Schema Versions page to see if all clients connect with known schemas (having an ID).
  If this is the case, you can enable strict client schema validation.
  This is recommended to ensure all schema versions are known to the server, i.e., to filter out unknown types.
* No client updates are required.

2026-04-09: Client schema validation
------------------------------------
ObjectBox version: 5.3.1-next-2026-04-08

* **Breaking change:** By default, the server now only lets clients log in if their schema is known to the server and enabled.
  This prevents clients with outdated/unknown schemas from connecting.
  _Note:_ this was reverted to non-strict by default in the 2026-04-17 release; see above.
* Using probabilistic checks to validate allocation states (via GWP ASan)
* Internal fixes and improvements

Upgrade notes:

* Carefully review the client schema validation.
  Do you have all schema versions of your clients available and enabled on the server?
  It is recommended to test client versions against the schema validation before deploying to production.
  If you cannot enforce client schema validation yet, disable it for now; however...
  It's recommended to enable it as soon as possible to prepare for future features that will depend on knowing the client's schema.
* The upgrade is still recommended even if client schema validation is disabled
  (for the fixes and additional validation).

2026-03-26: Customizable Sync Conflict Resolution
-------------------------------------------------
ObjectBox version: 5.3.1-2026-03-26

* Conflict resolution via sync clock and sync precedence
* Requires ObjectBox Sync clients supporting Sync clock and precedence properties (core version 5.3.1-2026-03-26)

2026-03-11: New config options, improved Sync History
-----------------------------------------------------
ObjectBox version: 5.2.0-next-2026-03-11

* New config option `logLevel` (JSON; `--log-level` CLI) to set the log level at startup
* New config option `fullSyncMessageSplitMb` to optimize full sync message splitting
* Admin Sync History: show the oldest history entry
* Admin Sync History: search by TX ID
* Admin Sync History: paging now scales regardless of the current position
* Admin Sync History: fix the number of items displayed

2026-03-08: Improved Diagnostics
--------------------------------
ObjectBox version: 5.2.0-next-2026-03-07

* Improved Sync history performance
* Introduced Sync protocol V10
* Change log level at runtime; via Admin UI
* More granular log levels that lead to less logs in "debug" mode
* Log levels "verbose" and "trace" can now be enabled for additional debug logging (requires DebugLog feature)
* Admin: added a new "Threads" status tab for expert analysis, e.g., download for ObjectBox support team
* Admin: added Log Events for sync message handling failures
* Admin: Log Event merging that collapses multiple occurrences of similar log events into a single one
* Admin: Status tab "Count and Sizes" now only counts all objects on click to preserve resources
* Admin: Status tab "Count and Sizes" now has a sum row at the bottom
* Admin: Status tab "System and Info" now shows additional information
  * Process memory / RSS
  * Database size and free disk size
  * CPU counts and loads
* Tuned down the default number of workers match the number of hardware threads.
  Before, it was set to three times that value, which could impact IO-bound systems.
  Consider tuning this value for your specific system if you have high concurrency.
* Client reported errors are now viewable from Log Events (requires Sync protocol V10 on the client side)
* Fixed setting automatic `maxReaders` value for default workers with high hardware thread count.
* New expert configuration option `maxReaders` to limit the number of concurrent readers;
  typically, you should not touch this and should trust the default value.

2026-02-16: Batch updates for Sync clients
------------------------------------------
ObjectBox version: 5.1.1-pre-2026-02-16

* Updates to clients are now sent batched (individual updates are merged into a single message):
  this significantly improves performance for "catching up" after being offline.
* Remove operations originating on the server (e.g., via MongoDB) are now filterable
* Admin: new "Counts and Sizes" view (via Status page) to give an overview over all types their object counts and sizes
* Old sync history logs are now evicted on server startup if the history limit is already exceeded.
* Admin: fix reload via browser to stay on the page
* Admin: schema view to display flags as text

2026-02-10: Limit Sync history via JSON
---------------------------------------
ObjectBox version: 5.1.1-pre-2026-02-09

* The Sync history can now be limited via JSON config (historySizeMaxKb and historySizeTargetKb).
  Setting a maximum size causes old sync history to be deleted automatically.
* Admin: refresh button for the data view

2026-01-20: Filterable Removes
------------------------------
ObjectBox version: 5.1.0-2026-01-19

* Synced "remove" operations can now be filtered (via Sync Filters):
  for this to work, clients must enable the new RemoveWithObjectData sync flag
* Introduced Sync protocol V8
* Raised minimum sync protocol to V5 (2024-09; client versions 4.0.x or higher)
* Minor internal improvements and fixes

2025-12-15: MongoDB Remove fix
------------------------------
ObjectBox version: 5.0.0-2025-12-15

* Fix for a rare condition in which applying a remove operation to MongoDB failed.

2025-12-10: Name mappings for MongoDB
-------------------------------------
ObjectBox version: 5.0.0-2025-12-10

* Define external names for types, properties and relations to "map" to a different collection/field name in MongoDB.  
  Note: Sync clients already allow you to define external names via annotations.
* MongoDB: allow conversion integer type conversion (32 vs 64 bits) from MongoDB to ObjectBox
  (types do not have to match exactly)
* Admin: the Schema view now shows if external name of types and properties if configured
* Admin: the Schema view now shows the type as text (e.g. "String") instead of the internal type ID
* Fix external type change detection when changed in the model

2025-12-05: Sync Filter default variable values
-----------------------------------------------
ObjectBox version: 5.0.0-2025-12-05

* Sync filters: added support for default variable values, e.g. `${client.team ?? "green"}`
* Sync filters optimizations

2025-12-04: Sync Filters IN condition
-------------------------------------
ObjectBox version: 5.0.0-2025-12-04

* Sync filters: added support for IN conditions allowing to filter objects based on multiple values.
  _Note:_ there are some minor optimizations outstanding, which are expected for the next update.

2025-11-26: MongoDB change stream fix
-------------------------------------
ObjectBox version: 5.0.0-2025-11-26

* MongoDB changes were reported as an error if an updated document was deleted since the update.
  This is now handled gracefully.
  The debug logs will show this as "Skipping MongoDB change for a doc that does not exist anymore" along with its ID.

2025-11-24: Sync optimizations
------------------------------
ObjectBox version: 5.0.0-2025-11-24

* Initial full client sync: optimized the order of types, e.g. sync types without dependencies first
* Sync filters: optimizations, especially for connected clients
* Improved warning event logs for MongoDB changes (e.g. include offending MongoDB document)

2025-11-20: Sync filter relation fix
------------------------------------
ObjectBox version: 5.0.0-2025-11-20

* Sync filters: fix filters for many-to-many relations, which did not consider user-specific variables
* JSON config: allow keys starting with an underscore to allow comments and temporarily disable setting elements
* Prometheus: fix missing content header so `fallback_scrape_protocol` is not required anymore

2025-11-19: Debug log flags via JSON config
-------------------------------------------
ObjectBox version: 5.0.0-2025-11-19

* JSON config: added debug log flags for internal components
* JSON config: detect unknown JSON elements, e.g. fail on typos
* MongoDB export: removed (excessive) debug logs for compression

2025-11-15: Fix Sync filter performance
---------------------------------------
ObjectBox version: 5.0.0-2025-11-15

* Fixed an issue with Sync filters that led to poor client synchronization performance.
* Admin: fix "Clients TXs behind" Sync statistic to consider sync filters
* Minor tweak for bulk put operations to MongoDB

2025-11-13: Faster Sync to MongoDB
----------------------------------
ObjectBox version: 5.0.0-2025-11-11

* Data synchronization to MongoDB is now faster for transactions with multiple objects of the same type.
  Note: if you update multiple objects, use a single transaction to improve performance (in general).
  Hint: try to avoid switching object types for put and remove operations often;
  MongoDB is faster for consecutive operations of the same object type.

2025-11-11: New MongoDB Connector option flags
----------------------------------------------
ObjectBox version: 5.0.0-2025-11-11

* When syncing from MongoDB, there is a new global flag that creates empty lists for absent list values.
* For data conversion from/to MongoDB, there is a new strict option for each direction,
  which will stop sync on conversion errors.
  This may be useful e.g. during development to ensure no data glitch is forgotten.

2025-11-08: MongoDB Connector improvements
------------------------------------------
ObjectBox version: 5.0.0-2025-11-08

* The import phase of "MongoDB full sync" is now faster.
  By using larger batches, processing got more efficient and also results in fewer Sync history entries.
* Many-to-many relations synced from MongoDB are now considered by sync filters more reliably.
  With MongoDB, we saw some scenarios where many-to-many relations where synced before the actual target objects.        
  Since sync filters did not have sufficient information, these relations were filtered out before.

2025-10-10: JWT and MongoDB improvements
----------------------------------------
Update advise: update asap if you are using MongoDB Sync Connector.

ObjectBox version: 5.0.0-rc-2025-10-10

* JWT and Sync filters: values from nested claims in the JWT JSON are now available in sync filters
* JWT: allow `aud` to be a array (single string only)
* MongoDB connector: making Sync to MongoDB more robust, e.g. always using majority read concern

2025-10-02: Minor fixes and improvements
----------------------------------------
**Note: Sync filters require version 5.0 of ObjectBox sync clients.**

ObjectBox version: 5.0.0-rc-2025-10-02

* Incoming objects from Sync (clients) are now checked more strictly.
* Fix MongoDB CLI arguments when a configuration file is used.
* Internal improvements and dependency updates

2025-09-16: Sync filter updates, client filter variables
--------------------------------------------------------
**Note: Sync filters require version 5.0 of ObjectBox sync clients.**

* Detect when sync filters are changed for a client and enforce a complete sync from scratch.
* Client filter variables: clients can now send variables to the Sync Server, which are available in sync filter
  expressions.

2025-08-28: JSON model fix for external types and names
-------------------------------------------------------
* Parsing the JSON model file with externalType or externalName field fixed
* Sync filters: added `${...}` variable syntax for special characters

2025-08-21: Sync filter fix for vector types
--------------------------------------------
* Fixes "Float vector indexes are not supported" when using vectors in sync filter expressions
* MongoDB Sync Connector: add mapping for MongoDB's decimal128 type to string (via external property type)
* Minor dependency updates

2025-08-02: Filter expression string value improvements
-------------------------------------------------------
* Sync filter expression improvements for string values:
  allow single quotes in addition to double quotes, allow escapes using the `\` character.

2025-08-01: Sync filters and user-specific sync (beta)
------------------------------------------------------
* Sync filters: configure expressions for the Sync Server to filter objects that are to by synced.
* User-specific sync: sync filter expression can use user-specific variables and thus enable user-specific sync.
  This is a major feature that allows clients to sync only partial (individual) data.
* JWT claims available as user-specific sync filter variables.
  Data send by the clients via JWT is available to the sync filter expressions.
  Check your JWT provider how you can add the claims that you need to your JWT.

This beta version has a few known limitations that will be addressed in one of the next versions:

* When sync filter expressions changed, it's not yet handled.
  Clients may still keep old data previously synced by old filters.
  In a new version, we will likely enforce a complete sync from scratch when filters change
  so that clients have consistent data.
* It's possible to change the value of a property, which is used in a sync filter expression.
  For example, consider a property `team` that is used in a sync filter expression.
  One client changes the team from "blue" to "green".
  The server now correctly syncs the change to "team green" clients.
  However, it is not yet deleted from "team blue" clients.
* JWT claims are only the first variables available to sync filter expressions.
  We are currently collecting customer requirements to add more variables and user information.
  Check with the ObjectBox to ensure that your needs are covered.

2025-07-21: MongoDB grant check fix
-----------------------------------
* MongoDB Connector: when using a MongoDB without authentication, do not display warnings in the status page.

2025-07-17: MongoDB user grant checks and maintenance
-----------------------------------------------------
* MongoDB Connector: improved error handling; some errors only showed up in debug logs.
* MongoDB Connector: fix to only sync entity types that are actually enabled for sync.
* Admin: fixed GraphQL page (this time pinning GraphiQL to version 4.1)
* Admin: MongoDB status page now shows the MongoDB user and warnings if it does not have enough privileges for Sync.
* Admin: Special connection state if full sync was not yet performed
* Docker image: adding various Linux utility packages that are useful to debug/troubleshoot:
  iputils, iproute, procps-ng, strace, lsof, nmap-ncat
* Internal improvements, e.g. updated dependencies and compiler to new major versions

2025-06-02: Admin Fixes
-----------------------
* Admin: fixed GraphQL page
* Admin: minor UI improvements in the menu (icons, padding)

2025-05-27: Public docker image and major improvements
------------------------------------------------------
* The Sync trial is now distributed publicly as a Docker image via Docker Hub
* New "JSON to native" property type to convert strings to nested documents in MongoDB; requires 4.3 client releases
* Increase maximum Sync message size to 32 MB
* JWT authentication: public keys URLs can now refer to directly to PEM public key or X509 certificate files
* Admin fixes

2025-05-05: MongoDB initial Sync, etc.
--------------------------------------
* Import initial data from MongoDB, pick-up sync at any point.
* Admin: new admin page for full-syncs with MongoDB
* Admin: better display of large vectors in data view; display only the first element and the full vector in a dialog
* Admin: detect images stored as bytes and show them as such (PNG, GIF, JPEG, SVG, WEBP)
* Admin: new log events for important server events, which can be viewed on new Admin page

Earlier versions
----------------
We started this changelog only in May 2025, when the Sync Server was first released as a public Docker image.
Earlier versions, which were provided individually, are not listed here.
