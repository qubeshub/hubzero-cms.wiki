# Logs

Publication logs are located in `app/site/publications/###/###/logs`. If you have the right access (member of group `access-content`), then you can access the logs.

On production, the `app` directory is in `/var/www/qubeshub`. Simply log in via `ssh` (for example `ssh su-mdlama@qubeshub.org`), change directory, and then view logs.

Other logs:
```
Drew, your privileges include "access-logs".  That's a group name that gives read access to most logs.  In a terminal, you should be able to do, without any sudo operation, something like:

grep publications/2546 /var/log/httpd/qubeshub-access.log

which will give you times and IP addresses.  You can also look into /var/log/httpd/daily and /var/log/httpd/imported.  In there you'll have to use zgrep instead of grep.
```