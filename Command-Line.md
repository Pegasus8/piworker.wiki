# Users Management
- To create a new user:
    ```bash
    ./piworker --new-user --username Martin --password Hello1234 -admin
    ```
- To change the password of an existent user:
    ```bash
    ./piworker --change-password --username Martin --new-password MyNewPassword5678
    ```

_TO-DO (#112)_

# Service Management
- Install:
    ```bash
    ./piworker --service install
    ```
- Delete:
    ```bash
    ./piworker --service delete
    ```
- Start:
    ```bash
    ./piworker --service start
    ```
- Stop:
    ```bash
    ./piworker --service stop
    ```
- Status:
    ```bash
    ./piworker --service status
    ```

# Logging
- Log to console (by default PiWorker saves the logs to a file inside the directory `./logs`):
```bash
./piworker --log-to-console
```
_This is mainly useful for debugging purposes._

_TO-DO (#113)_
