
# 日時ジョブ

| 時刻 | コマンド | タイトル |
| --- | --- | --- |
| 00:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''MyModel.some_process'\''' |  |
| 00:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && RAILS_ENV=production bundle exec rake my:rake:task --silent' |  |
| 00:00:00 | /bin/bash -l -c '/usr/bin/my_great_command' |  |
| 00:20:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && RAILS_ENV=production bundle exec rake app_server:task --silent' | Test Job |
| 03:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''MyModel.some_process'\''' |  |
| 03:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && RAILS_ENV=production bundle exec rake my:rake:task --silent' |  |
| 03:00:00 | /bin/bash -l -c '/usr/bin/my_great_command' |  |
| 04:30:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''MyModel.task_to_run_at_four_thirty_in_the_morning'\''' |  |
| 04:30:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''Mymodel.task_to_run_in_two_times_every_day'\''' |  |
| 06:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''MyModel.some_process'\''' |  |
| 06:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && RAILS_ENV=production bundle exec rake my:rake:task --silent' |  |
| 06:00:00 | /bin/bash -l -c '/usr/bin/my_great_command' |  |
| 09:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''MyModel.some_process'\''' |  |
| 09:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && RAILS_ENV=production bundle exec rake my:rake:task --silent' |  |
| 09:00:00 | /bin/bash -l -c '/usr/bin/my_great_command' |  |
| 12:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''MyModel.some_process'\''' |  |
| 12:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && RAILS_ENV=production bundle exec rake my:rake:task --silent' |  |
| 12:00:00 | /bin/bash -l -c '/usr/bin/my_great_command' |  |
| 12:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''Task.do_something_great'\''' |  |
| 15:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''MyModel.some_process'\''' |  |
| 15:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && RAILS_ENV=production bundle exec rake my:rake:task --silent' |  |
| 15:00:00 | /bin/bash -l -c '/usr/bin/my_great_command' |  |
| 18:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''MyModel.some_process'\''' |  |
| 18:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && RAILS_ENV=production bundle exec rake my:rake:task --silent' |  |
| 18:00:00 | /bin/bash -l -c '/usr/bin/my_great_command' |  |
| 18:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''Mymodel.task_to_run_in_two_times_every_day'\''' |  |
| 21:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''MyModel.some_process'\''' |  |
| 21:00:00 | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && RAILS_ENV=production bundle exec rake my:rake:task --silent' |  |
| 21:00:00 | /bin/bash -l -c '/usr/bin/my_great_command' |  |

# 月次ジョブ

| 日 | 時刻 | コマンド | タイトル |
| --- | --- | --- | --- |
| 27 | 00:00:00 | /bin/bash -l -c 'src/test.php' | Sample Batch |
| 28 | 00:00:00 | /bin/bash -l -c 'src/test.php' | Sample Batch |
| 29 | 00:00:00 | /bin/bash -l -c 'src/test.php' | Sample Batch |
| 30 | 00:00:00 | /bin/bash -l -c 'src/test.php' | Sample Batch |
| 31 | 00:00:00 | /bin/bash -l -c 'src/test.php' | Sample Batch |

# そのほかのジョブ

| 月 | 日 | 時刻 | コマンド | タイトル |
| --- | --- | --- | --- | --- |

# ジョブ一覧

## /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''MyModel.some_process'\'''

| コマンド | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''MyModel.some_process'\''' |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31 |
| 時刻 | 00:00:00,03:00:00,06:00:00,09:00:00,12:00:00,15:00:00,18:00:00,21:00:00 |

## /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && RAILS_ENV=production bundle exec rake my:rake:task --silent'

| コマンド | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && RAILS_ENV=production bundle exec rake my:rake:task --silent' |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31 |
| 時刻 | 00:00:00,03:00:00,06:00:00,09:00:00,12:00:00,15:00:00,18:00:00,21:00:00 |

## /bin/bash -l -c '/usr/bin/my_great_command'

| コマンド | /bin/bash -l -c '/usr/bin/my_great_command' |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31 |
| 時刻 | 00:00:00,03:00:00,06:00:00,09:00:00,12:00:00,15:00:00,18:00:00,21:00:00 |

## /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''MyModel.task_to_run_at_four_thirty_in_the_morning'\'''

| コマンド | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''MyModel.task_to_run_at_four_thirty_in_the_morning'\''' |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31 |
| 時刻 | 04:30:00 |

## /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''Mymodel.task_to_run_in_two_times_every_day'\'''

| コマンド | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''Mymodel.task_to_run_in_two_times_every_day'\''' |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31 |
| 時刻 | 04:30:00 |

## /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''Mymodel.task_to_run_in_two_times_every_day'\'''

| コマンド | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''Mymodel.task_to_run_in_two_times_every_day'\''' |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31 |
| 時刻 | 18:00:00 |

## /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''Task.do_something_great'\'''

| コマンド | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && bundle exec script/runner -e production '\''Task.do_something_great'\''' |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31 |
| 時刻 | 12:00:00 |

## /bin/bash -l -c 'src/test.php'

Sample Batch

```

Sample Batch

Comment

```

| コマンド | /bin/bash -l -c 'src/test.php' |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 27,28,29,30,31 |
| 時刻 | 00:00:00 |

## /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && RAILS_ENV=production bundle exec rake app_server:task --silent'

Test Job

```
Test job summary
```

| コマンド | /bin/bash -l -c 'cd /home/runner/work/actions-sandbox/actions-sandbox/actions-cron2docs-whenever && RAILS_ENV=production bundle exec rake app_server:task --silent' |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31 |
| 時刻 | 00:20:00 |
