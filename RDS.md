relational databse service

tables - traditional spreadsheet rows data items columns fields in the data space

when to use: Generealy used for OLTP (online transaction Processing) workloads

compatible with SQL Server (microssoft) Oracle MySQL PostgreSQL MariaDB Aurora (amazon)

up and running in minutes (used to take for all this take 8 days manually or longer) multi az failover compatability automated backups

OLTP: processes data from transactions in real-time, eg customer orders, banking transactions, payments and booking systems data processing and completing large amount of transaction in rel time

OLAP (Online Analytics Processing): process complex queries to anazyze historical data e.g. net profit figures from the past 3 years and sales forecasting all about data analysis using l arge complex queries that take long t ime to complete ex. net profit analysis large amounts of data analysis not transactional

RDS is for OLTP workloads not suitable for OLAP (use redshift)

Multi-AZ not available in free tier

Multi AZ
it is an exact copy of your production database in another availability zone you have a primary rds (ex us-east-1a) production (connected to application (ec2s)) and a standby rds in a different az (ex us-east-1b) replicated from primary invisbile and inaccesible from accplication servers. if something goes wrong with primary (hardware issue/az issue) we have this standby and rds with automatically failover to this standby instance AWS handles all the replication between, no config necessary Write to primary will automatically sync to standby rds All rds (SQL server, oracle, MySQL, PostgreSQL, MariaDB) can enable multi az Main pupose :provide resilience and keep application running if failure/or maintenance. RDS will automaticall failover to standby so operations can resume quickly Disaster recovery, not for scaling out/improving performance (application servevrs can't connect to primary and standby rds at the same time) An exact copy of your production db in another AZ used for DR in event of failure RDS will automatically failover to standby

Read Replicas
A read only copy of the primary database Great for read heavy workloads, take read workloads off of primary can be in the same AZ as primary, cross az (different AZ) or cross region(different region) each read replica has its own DNS endpoint, different to that of the primary Read Replicas can be promoted to their own database however this will break the replication from the primary database will give us 2 completely independent databases with read/write capabilities. Scaling read performance (used for scaling, NOT for DR) Requires automatic BAckup enabled (enabled by default) Multiple read replicas are supported (up to 5 read replicas to each databse instance Read only copy of your primary in the same AZ, cross AZ or cross region used to inscrease or scale read performance great for heavy workloads and takes the oad off your primary db for read-only workloads, e.g. business intelligence reporting jobs.

RDS Backups
Database snapshots manual, ad-hoc, user-initated. Provides a snapshot of the storage volume attached to the DB instance. not automated, user-initiated no retention period (not deleted even after you delete the original RDS instance, including any automated backups) backup to a known state. Can restore to that specific state at any time

Automated Backup Enabled by default Creates daily backups or snapshots that run during a backup window that you define Transaction logs are used to replay transactions Allows a Point-in-time Recovery. recover your db to any point in time within your defined "retention period of 1-35 days. Full daily backup. RDS takes a full daily backup/snapshot into an s3 and also stores transaction logs throughout the day Recovery. When you do a recovery, AWS will first choose the most recent daily backup and then apply transaction logs relevant to that day up to the recovery point stored in s3 free storage space equal to the size of your backup Defined backup window. during this time storage I/o may be suspended for few seconds while the bckup process initializes and you may experience increased latency at this time

General Restored version of the database wil always be a new RDS instance with a new DNS endpoint Encryption at rest. Can enable the encryption in the console with encryption option at creation time Encryption is done using aws' KMS service. AES-256 encryption This encryption includes all the underlying storage, automated backups, snapshots, logs and read replicas Can only be enabled at creation time. and you canot enable encryption on an uncrypted RDS DB instance (and vice cersa) To do this. Take a snapshot of an encrypted DB, encrypt the snapshot then restore that db from that snapshot and the db will be encrypted only enable at creation can not do later, neet to ^^

Automated snapshot automated by default, you define backup window, daily backup, point-in-time snapshot plus transaction logs retention period 1-35 days Can be used to recorer your database to any point in time within that retention period

DB snapshot (manual) user initiated, ad hoc, point-in-time snapshot only, no retention period, stored indefinitely Used to backup your DB instance to a known state and restore to that specific state at any time, e.g. before making a change to the database