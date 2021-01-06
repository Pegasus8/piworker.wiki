#### Note:
To be clear, the `./piworker` means that we're running the executable (alongside the flags), so if your executable is in the directory `$HOME/MyTinnyFolder/PiWorker/` you'll need get into that directory first, running `cd $HOME/MyTinnyFolder/PiWorker/`. Maybe you are thinking, why not just run `./$HOME/MyTinnyFolder/PiWorker/piworker ...`? You should not do that because it will cause the creation of all the configuration/data files on your current directory ([#249](https://github.com/Pegasus8/piworker/issues/249)), omitting the previous data. 

# Users Management
Command | Description
--- | ---
```./piworker --new-user --username <user> --password <password> -admin``` | Create a new user. The flag `-admin` can be omitted if you don't want to give him administrator rights.
```./piworker --change-password --username <user> --new-password <new-password>``` | Change the password of an existent user.

_TO-DO ([#112](https://github.com/Pegasus8/piworker/issues/112))_

# Service Management
The commands related with the service need to be executed with superuser rights, so add `sudo` at the beginning of them.
Command | Description
--- | ---
```./piworker --service install``` | Install the service.
```./piworker --service delete``` | Remove the service (if was already installed).
```./piworker --service start``` | Start the service (must be installed first).
```./piworker --service stop``` | Stop the service if it was running. This does not prevent it from running again on a reboot.
```./piworker --service status``` | Get the current status of the service.

# Logging
Command | Description
--- | ---
```./piworker --log-to-console``` | Log to the console (by default PiWorker saves the logs to a file inside the directory `./logs`). Mainly useful for debugging purposes.

_TO-DO ([#113](https://github.com/Pegasus8/piworker/issues/113))_
