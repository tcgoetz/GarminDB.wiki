# Using It After Installing with pip

* Get help on all of the options by running `garmindb_cli.py --help` in a terminal.
* Starting out: download all of your data and create your db by running `garmindb_cli.py --all --download --import --analyze` in a terminal.
* Incrementally update your db by downloading the latest data and importing it by running `garmindb_cli.py --all --download --import --analyze --latest` in a terminal.

# Using It from the Source Tree

The source scripts are automated with [Make](https://www.gnu.org/software/make/manual/make.html). Run the Make commands in a terminal window. You may need to reconfigure the file and directory paths in the variables found in `defines.mk`.

* You need `git` on your machine first. If you don't have `git`, [install](https://help.github.com/en/articles/set-up-git#setting-up-git) it.
* Git clone GarminDB repo. Get the command from the green button on the project home page.
* Next you will need `make`. If you don't have it installed:
  * On MacOS, [install](https://stackoverflow.com/questions/11494522/installing-make-on-mac) it.
  * On Ubuntu, install `make`: `apt-get install make`.
* Run `make setup` get the scripts ready to process data.
* Run `make create_dbs` to start exporting your daily monitoring data. You need to run this at least once to get some data into your DB. The import command in the next line can't calculate the dates to import until there s data in the DB.
* Keep all of your local data up to date by running only one command: `make`.
* Import your FitBit daily CSV files by downloading them and running `make fitbit`. I wrote this to get my historical FitBit data into the DB, I do not currently use FitBit and do not plan to do any more work in this area.
* Import your Microsoft Health daily CSV files by downloading them and running `make mshealth`.
I wrote this to get my historical MS Health data into the DB, I do not currently use MS Health or a MS Band and do not plan to do any more work in this area.
* Rebuild the DB from downloaded files by running: `make rebuild_dbs`.
* Run `make graphs` to generate some default graphs.
* Run `make backup` to backup your DBs.

# Notes:
* On OSX, the Garmin Connect username and password will be loaded from the keychain if possible. If you have signed in to Garmin Connect in Safari and you answered 'yes' when asked about saving your username and password, then they are saved in the keychain. If you are using [iCloud Keychain](https://support.apple.com/en-us/HT204085), then they are not available to the script and you need to make a copy of the saved credentials in the Login Keycahin. You can do this with [Keychain Access.app](https://www.macworld.com/article/2862956/how-to-better-manage-passwords-with-keychain-access.html). Search for the Garmin Connect entry in the iCloud Keychain and make a copy of it into the Login Keychain.

# Copying Files from a locally Connected Watch

You can import your data from your locally connected watch instead of downloading from Garmin Connect.

Here's a user submitted recipe for Windows:

* Downloaded MTP Drive, to give a Drive letter to my watch (Windows Only)
* Configured ~/.GarminDb/GarminConnectConfig.json
*   directories.relative_to_home: false
*   directories.base_dir: "."
*   directories.mount_dir: "Y:/"
* ran garmindb_cli.py --all --copy --import --analyze --latest
