# Description
We are using the [jquery-localize v0.1.0](https://github.com/coderifous/jquery-localize) plugin by [coderifous](https://github.com/coderifous) to handle multiple languages in the plugin.

The default language is English but if the default browser language is different and there is a `.json ` file for this language the plugin is going to replace the English words.

#### Supported Languages

* :gb: English _[Default]_
* :cn: Chinese

# How to translate the plugin

1. Create a new `.json` file in `/vbsplugin-resources/`
2. Name it `vbsplugin-localization-LANG.json` where LANG is the language code.
3. Fill the file with all the labels and their translation.
4. Enjoy your work


## Label Names and Translations

## Main Tab
| Label Name        | English                              | 中国                 |
|-------------------|--------------------------------------|----------------------|
| table-title       | List of all the Enabled Backup Plan: | 已启用的虚拟机备份策略： |
| thead-vm          | VM                                   | 虚拟机名称             |
| thead-type        | Type                                 | 备份策略              |
| thead-schedule    | Schedule                             | 备份周期              |
| thead-time        | Time                                 | 备份时间              |
| thead-restriction | Restriction                          | 备份限制              |
| thead-limit       | Limit of the Restriction             | 备份限制数             |
| tbody-incremental | Incremental (Snapshots)              | 增量备份（快照）        |
| tbody-full        | Full (Export)                        | 完全备份（导出）        |
| tbody-everyday    | Everyday                             | 每天                  |
| tbody-number      | Number of backups to keep            | 按备份数量             |
| tbody-old         | Delete backups older than (days)     | 按备份时间（天）        |
| tbody-monday      | Monday                               | 周一                  |
| tbody-tuesday     | Tuesday                              | 周二                  |
| tbody-wednesday   | Wednesday                            | 周三                  |
| tbody-thursday    | Thursday                             | 周四                  |
| tbody-friday      | Friday                               | 周五                  |
| tbody-saturday    | Saturday                             | 周六                  |
| tbody-sunday      | Sunday                               | 周日                  |
| tbody-weeklynoday | Weekly (no day specified)            | 按周（未指定任何一天）   |

## VM Tab
| Label Name         | English                           | 中国             |
|--------------------|-----------------------------------|-----------------|
| backup-title       | Backup                            | 备份             |
| backup-enable      | Enable                            | 启用             |
| type-title         | Type                              | 备份策略         |
| type-incremental   | Incremental (Snapshots)           | 增量备份（快照）   |
| type-full          | Full (Export)                     | 完全备份（导出）   |
| schedule-title     | Schedule                          | 时间计划         |
| schedule-intervals | Intervals:                        | 备份周期：        |
| schedule-weekly    | Weekly                            | 按周             |
| schedule-daily     | Daily                             | 按天             |
| schedule-time      | Time:                             | 时间：           |
| schedule-h         | h                                 | 时              |
| schedule-m         | m                                 | 分              |
| schedule-monday    | Monday                            | 星期一           |
| schedule-tuesday   | Tuesday                           | 星期二           |
| schedule-wednesday | Wednesday                         | 星期三           |
| schedule-thursday  | Thursday                          | 星期四           |
| schedule-friday    | Friday                            | 星期五           |
| schedule-saturday  | Saturday                          | 星期六           |
| schedule-sunday    | Sunday                            | 星期日           |
| limits-title       | Restriction                       | 备份限制          |
| limits-number      | Number of backups to keep:        | 保留备份数：      |
| limits-time        | Delete backups older than (days): | 保留备份天数：     |
| btn-save           | Save Changes                      | 保存更改         |