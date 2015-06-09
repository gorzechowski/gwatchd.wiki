# Synchronize Job

## Description
This job synchronizes remote directory with local directory using [Rsync](http://rsync.samba.org/).

## Configuration

Required properties:

| Property                       | Description                          |
| -----------------------------: | ------------------------------------ |
| target.user `<string>`         | Destination user name                |
| target.hosts `<sequence>`      | Destination hosts list               |
| target.path `<string>`         | Destination path - dir property only |
| dirs `<map>`                   | Directories to watch                 |

Optional properties:

| Property                           | Description                                                      |
| ---------------------------------: | ---------------------------------------------------------------- |
| ssh.identityFile `<string>`        | Identity key file path                                           |
| ssh.configFile `<string>`          | Config file path                                                 |
| ssh.port `<integer>`               | Port                                                             |
| ssh.options `<sequence>`           | Options list                                                     |
| dirs._dir_.includes `<sequence>`   | Includes list                                                    |
| dirs._dir_.excludes `<sequence>`   | Excludes list                                                    |
| delay `<integer>`: 100             | Time in ms measured from inotify event, after which RSync starts |
| log.maxFileSize `<integer>`: 5120  | Max size of job log file in kilobytes                            |


Example config:
```yaml
target:
  user: user
  hosts:
    - 127.0.0.1

ssh:
  identityFile: /home/user/.ssh/key
  port: 22
  options:
    - StrictHostKeyChecking=no

dirs:
  /dir1/:
    target:
      path: /dir1-mirror/
      user: root
    ssh:
      port: 2222

  /dir2/:
    target:
      path: /dir2-mirror/
    excludes:
      - "*.git"
``` 