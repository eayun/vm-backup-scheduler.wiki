#Build

_Works on CentOS 6.5_

1. Go to the root folder of the project
2. `$make`
3. `$cp [tar.gz] ~/rpmbuild/SOURCES/` where `[tar.gz]` is the name of the tar.gz file created by the previous command.
   * Maybe you are going to have to create the folder `~/rpmbuild/SOURCES/`, use `mkdir -p ~/rpmbuild/SOURCES/` to do it.
4. `$rpmbuild -ba engine-vm-backup.spec`


#Install
1. install the rpm under ~/rpmbuild/RPMS/[arch] into the same machine of the installed and setup-complete ovirt-engine
2. to setup vm-backup-scheduler, run: vm-backup-setup
3. to cleanup vm-backup-scheduler, run: vm-backup-cleanup

# how it works

![](http://ovirt-china.org/mediawiki/images/2/26/FeatureRequest_BackupVM_Overview.png)

# db structure:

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