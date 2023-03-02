
# 日時ジョブ

| 時刻 | コマンド | タイトル |
| --- | --- | --- |
| 00:00:00 | misc/hourly.sh -v |  |
| 00:00:00 | misc/every-3-hours.sh -v |  |
| 01:00:00 | misc/hourly.sh -v |  |
| 01:00:00 | /usr/bin/midnight-batch-1.sh -m 1 |  |
| 02:00:00 | misc/hourly.sh -v |  |
| 03:00:00 | misc/hourly.sh -v |  |
| 03:00:00 | misc/every-3-hours.sh -v |  |
| 03:00:00 | /usr/bin/midnight-batch-3.sh -m 1 |  |
| 04:00:00 | misc/hourly.sh -v |  |
| 05:00:00 | misc/hourly.sh -v |  |
| 06:00:00 | misc/hourly.sh -v |  |
| 06:00:00 | misc/every-3-hours.sh -v |  |
| 07:00:00 | misc/hourly.sh -v |  |
| 08:00:00 | misc/hourly.sh -v |  |
| 09:00:00 | misc/hourly.sh -v |  |
| 09:00:00 | misc/every-3-hours.sh -v |  |
| 10:00:00 | misc/hourly.sh -v |  |
| 11:00:00 | misc/hourly.sh -v |  |
| 12:00:00 | misc/hourly.sh -v |  |
| 12:00:00 | misc/every-3-hours.sh -v |  |
| 13:00:00 | misc/hourly.sh -v |  |
| 14:00:00 | misc/hourly.sh -v |  |
| 15:00:00 | misc/hourly.sh -v |  |
| 15:00:00 | misc/every-3-hours.sh -v |  |
| 16:00:00 | misc/hourly.sh -v |  |
| 17:00:00 | misc/hourly.sh -v |  |
| 18:00:00 | misc/hourly.sh -v |  |
| 18:00:00 | misc/every-3-hours.sh -v |  |
| 19:00:00 | misc/hourly.sh -v |  |
| 20:00:00 | misc/hourly.sh -v |  |
| 21:00:00 | misc/hourly.sh -v |  |
| 21:00:00 | misc/every-3-hours.sh -v |  |
| 22:00:00 | misc/hourly.sh -v |  |
| 23:00:00 | misc/hourly.sh -v |  |

# 月次ジョブ

| 日 | 時刻 | コマンド | タイトル |
| --- | --- | --- | --- |
| 1 | 00:00:00 | /usr/bin/beginning-of-month.sh -m 1 |  |
| 28 | 00:00:00 | /var/app/src/misc/tests/batches/end-of-month.php -m 1 |  |
| 29 | 00:00:00 | /var/app/src/misc/tests/batches/end-of-month.php -m 1 |  |
| 30 | 00:00:00 | /var/app/src/misc/tests/batches/end-of-month.php -m 1 |  |
| 31 | 00:00:00 | /var/app/src/misc/tests/batches/end-of-month.php -m 1 |  |

# そのほかのジョブ

| 月 | 日 | 時刻 | コマンド | タイトル |
| --- | --- | --- | --- | --- |
| 1 | 1 | 00:00:00 | src/misc/tests/batches/happy-new-year.sh |  |

# ジョブ一覧

## misc/hourly.sh -v

| コマンド | misc/hourly.sh -v |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31 |
| 時刻 | 00:00:00,01:00:00,02:00:00,03:00:00,04:00:00,05:00:00,06:00:00,07:00:00,08:00:00,09:00:00,10:00:00,11:00:00,12:00:00,13:00:00,14:00:00,15:00:00,16:00:00,17:00:00,18:00:00,19:00:00,20:00:00,21:00:00,22:00:00,23:00:00 |

## misc/every-3-hours.sh -v

| コマンド | misc/every-3-hours.sh -v |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31 |
| 時刻 | 00:00:00,03:00:00,06:00:00,09:00:00,12:00:00,15:00:00,18:00:00,21:00:00 |

## /usr/bin/midnight-batch-1.sh -m 1

| コマンド | /usr/bin/midnight-batch-1.sh -m 1 |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31 |
| 時刻 | 01:00:00 |

## /usr/bin/midnight-batch-3.sh -m 1

| コマンド | /usr/bin/midnight-batch-3.sh -m 1 |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31 |
| 時刻 | 03:00:00 |

## /usr/bin/beginning-of-month.sh -m 1

| コマンド | /usr/bin/beginning-of-month.sh -m 1 |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 1 |
| 時刻 | 00:00:00 |

## /var/app/src/misc/tests/batches/end-of-month.php -m 1

| コマンド | /var/app/src/misc/tests/batches/end-of-month.php -m 1 |
| --- | --- |
| 月 | 1,2,3,4,5,6,7,8,9,10,11,12 |
| 日 | 28,29,30,31 |
| 時刻 | 00:00:00 |

## src/misc/tests/batches/happy-new-year.sh

| コマンド | src/misc/tests/batches/happy-new-year.sh |
| --- | --- |
| 月 | 1 |
| 日 | 1 |
| 時刻 | 00:00:00 |
