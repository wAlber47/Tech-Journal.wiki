## Permissions Reminder
* Owner, Group, Everyone
* **4 = Read, 2 = Write, 1 = Execute**
* `chmod 777` should not be used.
* Keys commonly have 400 permissions.

## Permission Vulnerabilities
* To find all SUID programs, use:

`find <directory> -perm -u=s -type f 2>/dev/null`

* To find all world writable files/folders, use:

`find /usr -perm -o+w`

