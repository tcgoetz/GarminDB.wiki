The scripts are automated with [Make](https://www.gnu.org/software/make/manual/make.html). Run the Make commands in a terminal window. You may need to reconfigure the file and directory paths in the makefile variables.

* Git clone GarminDB repo. Get the command from the green button on the project home page.
* Run `make setup` get the scripts ready to process data.
* Run `make GC_DATE=<date to start scraping monitoring data from> GC_DAYS={number of days of monitoring data to download} GC_USER={username} GC_PASSWORD={password} scrape_monitoring` followed by `make import_monitoring` to start exporting your daily monitoring data. You need to run this at least once to get some data into your DB. The import command in the next line can't calculate the dates to import until there s data in the DB.
* Keep your Garmin daily monitoring data up to date by running `make GC_USER={username} GC_PASSWORD={password} import_monitoring` which will download monitoring fit files from the day after the last day in the DB and import them.
* Download and import weight data from Garmin Connect by running `make GC_DATE={date to start scraping monitoring data from} GC_DAYS={number of days of monitoring data to download} GC_USER={username} GC_PASSWORD={password} scrape_weight`
* Keep you local copy of your weight data up to date by running `make GC_USER={username} GC_PASSWORD={password} scrape_new_weight`. This command logs into Garmin Connect and navigates to the weight report, configures the graph for a year of data, and exports it.
* Keep all of your local data up to date by running only one command: `make GC_USER={username} GC_PASSWORD={password}`.
* Import your FitBit daily CSV files by downloading them and running `make import_fitbit_file`. I wrote this to get my historical FitBit data into the DB, I do not currently use FitBit and do not plan to do any more work in this area.
* Import your Microsoft Health daily CSV files by downloading them and running `make import_mshealth_file`.
I wrote this to get my historical MS Health data into the DB, I do not currently use MS Health or a MS Band and do not plan to do any more work in this area.
* Rebuild the DB by running: `make GC_USER={username} GC_PASSWORD={password} rebuild_dbs`.
* Run `make backup` to backup your DBs.

Notes:
* On OSX, the Garmin connect username and password will be loaded from the keychain if possible. If you have signed in to Garmin Connect in Safari and you answered 'yes' when asked about saving your username and password, then they are saved in the keychain. If you are using the iCloud keychain, then they are not available to thse script and you need to make a copy of the saved credentials in the login keycahin. You can do this with [Keychain Access.app](https://www.macworld.com/article/2862956/how-to-better-manage-passwords-with-keychain-access.html). Search for the Garmin Connect entry in the iCloud keychain and make a copy of it into the Login keychain.