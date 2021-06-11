In case your database becomes corrupted (computer crash or some other disaster), you may need to wipe out all of your mysql files, and start over from zero.

**Careful - these commands are destructive! You will lose all of your local databases and tables.**

```
brew services stop mariadb
trash /usr/local/var/mysql
brew reinstall mariadb
brew services start mariadb

sudo mysql_secure_installation
```

In the mysql installation wizard, type <kbd>ENTER</kbd>, <kbd>ENTER</kbd>, `root`, `root`, <kbd>ENTER</kbd>, <kbd>ENTER</kbd>, <kbd>ENTER</kbd>, <kbd>ENTER</kbd>

If it worked, you should be able to connect to your fresh, empty database.