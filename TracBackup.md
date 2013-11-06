<!-- Version: 2 -->
<!-- Author: trac -->
# Trac Backup
[[TracGuideToc]]

Since Trac uses a database backend, some extra care is required to safely create a backup of a [project environment](/wiki:TracEnvironment/). Luckily, [trac-admin](/wiki:TracAdmin/) has a command to make backups easier: `hotcopy`.

  _Note: Trac uses the `hotcopy` nomenclature to match that of [Subversion](http://subversion.tigris.org/), to make it easier to remember when managing both Trac and Subversion servers._

## Creating a Backup

To create a backup of a live TracEnvironment, simply run:

    
      $ trac-admin /path/to/projenv hotcopy /path/to/backupdir
    

[trac-admin](/wiki:TracAdmin/) will lock the database while copying.''

The resulting backup directory is safe to handle using standard file-based backup tools like `tar` or `dump`/`restore`.

Please, note, that hotcopy command does not overwrite target directory and when such exists, hotcopy ends with error: `Command failed: [Errno 17] File exists:` This is discussed in [trac:ticket:3198 #3198].

### Restoring a Backup

Backups are simply a copied snapshot of the entire [project environment](/wiki:TracEnvironment/) directory, including the SQLite database. 

To restore an environment from a backup, stop the process running Trac (i.e. the Web server or [tracd](/wiki:TracStandalone/)), restore the contents of your backup (path/to/backupdir) to your [project environment](/wiki:TracEnvironment/) directory and restart the service.

----
See also: TracAdmin, TracEnvironment, TracGuide, [trac:TracMigrate TracMigrate]
