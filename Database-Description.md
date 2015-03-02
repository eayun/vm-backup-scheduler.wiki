# Database Structure

Table task:

|name|value|description|
|----|-----|-----------|
|id|uuid|id of the task|
|task_status|integer|reference in TaskStatus.java|
|task_type|integer|reference in TaskType.java|
|backup_name|string|the backup vm or snapshot id(based on backup method)|
|create_time|date|the creation time of task|
|last_update|date|the last modify time of the task(usually modifying tasks's status)|

Table vm_policies:

|name|value|description|
|----|-----|-----------|
|id|uuid|id of the vm|
|enabled|boolean|if the policy is enabled, if not, the policy will not be scheduled to task at all|
|backup_method|integer|reference in BackupMethod.java|
|time_of_day|string|backup schedule time in one day|
|week_days|string|a string containing 7 binary digits, representing enabled or disabled from Sunday to Saturday|
|auto_delete_reserve_policy|integer|reference in AutoDeleteReservePolicy.java|
|auto_delete_reserve_amount|integer|the digit required for specific reserve policy(amount of days for Day or amount of backups for Quantity)|