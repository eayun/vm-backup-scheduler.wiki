Database Structure
==================

Table `task`
------------

| name          | value   | description                                                                                                                                                                                                         |
|---------------|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `id`          | uuid    | Task ID                                                                                                                                                                                                             |
| `task_status` | Integer | Reference in [TaskStatus.java](https://github.com/ovirt-china/vm-backup-scheduler/blob/2c8d55fa56a020bca870f93f792704f6517f4f93/src/main/java/org/ovirtChina/enginePlugin/vmBackupScheduler/common/TaskStatus.java) |
| `task_type`   | Integer | Reference in [TaskType.java](https://github.com/ovirt-china/vm-backup-scheduler/blob/e6998409a65ba7f7d4bccd881278f57c1225fbcc/src/main/java/org/ovirtChina/enginePlugin/vmBackupScheduler/common/TaskType.java)     |
| `backup_name` | String  | Backup VM or Snapshot ID (based on the backup method)                                                                                                                                                               |
| `create_time` | Date    | Creation time of the task                                                                                                                                                                                           |
| `last_update` | Date    | Last modify time of the task(usually modifying tasks's status)                                                                                                                                                      |

Table `vm_policies`
-------------------

| name                       | value   | description                                                                                              |
|----------------------------|---------|----------------------------------------------------------------------------------------------------------|
| id                         | uuid    | id of the vm                                                                                             |
| enabled                    | boolean | if the policy is enabled, if not, the policy will not be scheduled to task at all                        |
| backup_method              | integer | reference in BackupMethod.java                                                                           |
| time_of_day                | string  | backup schedule time in one day                                                                          |
| week_days                  | string  | a string containing 7 binary digits, representing enabled or disabled from Sunday to Saturday            |
| auto_delete_reserve_policy | integer | reference in AutoDeleteReservePolicy.java                                                                |
| auto_delete_reserve_amount | integer | the digit required for specific reserve policy(amount of days for Day or amount of backups for Quantity) |
