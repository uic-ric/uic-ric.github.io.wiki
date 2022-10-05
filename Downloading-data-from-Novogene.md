# Logging in
* Log in to the Novogene website. Usually, the user will share the URL, username, and password. [Example usftp21.novogene.com, http://hwftp.novogene.com/]
* Look at the directory structure where the data is stored. You will need complete path for getting data via wget command
* Using novagene download URL, username, password and data download directory structure - create wget command to download the data

```
wget -r --user=P202SC18101170-01_20181118_LSPgwh --password=kb66G0 ftp://128.120.88.242/C202SC18101170/raw_data
```