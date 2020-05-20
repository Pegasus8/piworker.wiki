The file `configs.json`, inside the directory `./configs`, contains (and will contain more) a lot of parameters that can be adapted easily to every user. If you don't want to get your hands dirty, no problem, the default settings should work good and won't give you problems. Otherwise, let me explain the content and modifications that you can find there.

> **Note**: some settings are not implemented but they will be. Don't worry, I'll tell you which ones.

<!-- Use js instead of bash. Bash can't have comments so, we won't be able to explain each setting. -->
```javascript
{
   "behavior": {
       // The frequency by which the trigger will be checked in milliseconds (1000ms = 1s).
      "loop-sleep(ms)": 500
   },
   "security": {
       // NOT IMPLEMENTED YET - IPs that will be rejected if they try to make use of the WebUI or the REST APIs.
      "denied-ips": ["192.168.5.12"],
      // NOT IMPLEMENTED YET - If the WebUI or APIs can be accessed by someone in your LAN (let's 
      // say, someone using your router).
      // What is a LAN? https://en.wikipedia.org/wiki/Local_area_network
      "local-network-access": true
   },
   "backups": {
       // NOT IMPLEMENTED YET - If your data should be backed on another path, just to make sure 
       // you won't lose them if something happens.
      "backup-data": false,
      // NOT IMPLEMENTED YET - As the previous setting, if your configs should be backed.
      "backup-configs": false,
      // NOT IMPLEMENTED YET - Where the backup of the data will be saved. Of course, to make it
      // effective, `backups.backup-data` must be `true`.
      "data-backup-path": ".",
      // NOT IMPLEMENTED YET - Where to save the backup of the configs, if enabled.
      "configs-backup-path": ".",
      // NOT IMPLEMENTED YET - The frequency by which the backups will be effectuated (in hours).
      "frequency(hs)": 24
   },
   "api-configs": {
       // Enable/disable the API that let you add new tasks (see https://github.com/Pegasus8/piworker/wiki/REST-APIs#new)
      "new-task-api": true,
      // Enable/disable the API that let you edit tasks (see https://github.com/Pegasus8/piworker/wiki/REST-APIs#update)
      "edit-task-api": true,
      // Enable/disable the API that let you delete tasks (see https://github.com/Pegasus8/piworker/wiki/REST-APIs#delete)
      "delete-task-api": true,
      // Enable/disable the API that let you obtain all the tasks (see https://github.com/Pegasus8/piworker/wiki/REST-APIs#get-all)
      "get-all-tasks-api": true,
      // Enable/disable the API of statistics about PiWorker and the host running it (see -).
      "statistics-api": true,
      // NOT IMPLEMENTED YET - Enable/disable the API that provides the logs of a task.
      "logs-api": true,
      // If the requests to the APIs must be authenticated or not. Must be always true if you are on a untrusted network.
      "require-token": true,
      // The key that is used to sign each token generated. Probably you don't want to change this.
      "signing-key": "77eaa14c-6d3c-4a33-8afb-192a5d4c976e",
      // How much time every token will be valid. By default, the duration is of 168 hours, which is 7 days.
      "token-duration(hs)": 168
   },
   "updates": {
       // NOT IMPLEMENTED YET - Automatically check if there are new versions of PiWorker.
      "daily-check": true,
      // NOT IMPLEMENTED YET - If there is a new version of PiWorker, it will be downloaded automatically.
      // Only valid if `updates.daily-check` is enabled.
      "auto-download": true,
      // NOT IMPLEMENTED YET - Avoid some known bugs published on GitHub by disabling specific functionalities.
      "bugs-prevention": true
   },
   "webui": {
       // Enable/disable the WebUI.
      "enabled": true,
      // NOT IMPLEMENTED YET - If a password is needed to make login. It goes hand in hand with enabling the use of APIs.
      "require-credentials": true,
      // The port by which the WebUI and the APIs are presented.
      "listening-port": "8080"
   },
   // This array contains the list of registered users. Generally no changes are needed here.
   // Want to add a user? take a look at this: https://github.com/Pegasus8/piworker/wiki/Command-Line#users-management
   "users": [
       {
         "username": "Martin",
         "password-hash": "$2a$04$OZfgtJnNHF0BpKDftLdNxebr4nbuzH5K8.V.rMqfQU17Tr2Q7.jSG",
         "admin": true
      },
      {
         "username": "Another user",
         "password-hash": "$2a$04$xMqJRunLI0lnltzYfETlLej3ox3Xzkkv5191GGiNftR/M3OLDKWhq",
         "admin": false
      }
   ]
}
```