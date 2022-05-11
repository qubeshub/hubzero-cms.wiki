# Logs

Publication logs are located in `app/site/publications/###/###/logs`. If you have the right access (member of group `access-content`), then you can access the logs.

On production, the `app` directory is in `/var/www/qubeshub`. Simply log in via `ssh` (for example `ssh su-mdlama@qubeshub.org`), change directory, and then view logs.

Other logs:
```
Drew, your privileges include "access-logs".  That's a group name that gives read access to most logs.  In a terminal, you should be able to do, without any sudo operation, something like:

grep publications/2546 /var/log/httpd/qubeshub-access.log

which will give you times and IP addresses.  You can also look into /var/log/httpd/daily and /var/log/httpd/imported.  In there you'll have to use zgrep instead of grep.
```

# Master Types

## Block Elements

Preserve project directory structure when transferring files to a publication?
- Yes, copy directory structure from project file repository
- No, do not copy directory structure. Append attachment ID to copied files to avoid name conflicts.
- No, do not copy directory structure. Append sequence number to copied files to avoid name conflicts.

Bundle multiple files?
- Yes, bundle multiple files in a zip. Include zip bundle(s) in archival package.
- No, serve multiple files individually. Add files individually in archival package.
- Yes, bundle multiple files in a zip. Add files individually in archival package.