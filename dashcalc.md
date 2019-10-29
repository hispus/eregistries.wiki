## About dashcalc
dashcalc.py is a Python 3 script that connects to an eRegistries DHIS2 system to analyze tracker data and write the district-level results of this analysis back into the system as aggregate data values at the clinic level. This is done so the analyzed data can be used in dashboards and data validation rules (which can send alerts to users).

dashcalc was designed for use with the [eRegistries app](https://github.com/HRHR-project/e-registry-app), but could be deployed for any other DHIS2 system using tracker capture.

dashcalc can run on the same system as the DHIS2 instance, or can run on any other server, as long as that server has network access to the DHIS2 instance, either locally or though the Internet.

This page describes how to deploy dashcalc.

## DHIS2 user account
To perform its job, dashcalc requires a DHIS2 account through which it can access the system. A simple way to configure this is to first create a user role (such as _dashcalc_) containing the single authority _Add/Update Data Value_. (Note that with just this single authority, a user may read and write data in DHIS2, but cannot log in and see any of the DHIS2 user interface.) Then create a user account to be used by the dashcalc script, and configure it with:

**field** | **value**
---- | ----
Username | any valid username
Password | a randomly-generated password is recommended
Roles | the single role you just created
Data capture and maintenance organisation units | the root organisation unit
Data output and analytic organisation units | the root organisation unit

## Server user account
dashcalc needs to run as some user on the server where it is located. On a development server, this may for convenience be the same account from which DHIS2 is run. On a production server, you may want to set up a more restrictive user account. The user account needs to have access through the network to the server where DHIS2 is running, and needs to be able to write log files to the directory _/usr/local/var/log/_. No other privileges are needed.

## Installation
The latest version of the dashcalc.py script can be downloaded from [here](https://raw.githubusercontent.com/hispus/eregistries/master/dashcalc.py). It can be placed anywhere you would like to run it from, for example, _/usr/local/dashcalc/dashcalc.py_.

dashcalc makes use of the following packages that can be installed with the Python 3 package manager pip3:

```bash
pip3 install requests
pip3 install python-dateutil
pip3 install numpy
```

## Configuration
When dashcalc runs, it needs the following configuration:

**field** | **value**
---- | ----
baseurl | The base URL of the DHIS2 system to acccess
username | The DHIS2 username for dashcalc
password | The DHIS2 password for dashcalc
orgUnitLevel | The organisation unit level used for comparison of lower-level data. For example, if facilities are to be compared with other facilities in their district, and the DHIS2 organisation unit level for district is 4, then this value should be 4.
peerLevel | (optional) The organisation unit level for the peers to compare with each other. For example, if facilities to be compared with each other are at level 6, then this value should be 6. If a peerLevel is not specified, it will default to the orgUnitLevel + 1.
count | (optional) The number of sequential past months (1 or more) for which to generate data. If not specified, defaults to 1 (the most recently-ended month.)
maxGetMonths | (optional) The maximum number of months that will be included in a single GET request for an indicator values. If not specified, all months (count + 2) will be included in the GET request. This can be used to avoid Gateway timeout errors by requesting fewer months, which will take less time per request.

These fields are read by dashcalc from a JSON configuration file of the following form ("peerLevel", "count", and "maxGetMonths" are optional):

```json
{
  "dhis": {
    "baseurl": "http://localhost:8080",
    "username": "admin",
    "password": "district",
    "orgUnitLevel": 4,
    "peerLevel": 6,
    "count": 6,
    "maxGetMonths": 4
  }
}
```
When you run dashcalc, you can give it the name of the configuration file (including the path if needed) as a command line argument. If you do not, dashcalc will look for the configuration file _/usr/local/etc/dashcalc.conf_.

Since the configuration file contains the username and password of the account used by the script to access DHIS2, it's suggested to make the file readable only by the server user account and none other. For example:

```bash
sudo chown dhis /usr/local/etc/dashcalc.conf
sudo chmod 600 /usr/local/etc/dashcalc.conf
```

## Cron job
Finally, you need to set up a cron job to run dashcalc. It really only needs to be run once on the first day of each month, assuming that no event data in DHIS2 for the previous month will change. However for simplicity it does not hurt to run the job daily. That way if any previous month data is corrected for any reason, the correction will be reflected in the dashboards. Also, if the job is prevented from running successfully for any reason on the first day of the month, the data will be produced on the first day of the month that the script runs successfully.

For example, to run the script every night at 2am, you could make the following crontab entry:

```cron
0 2 * * * /usr/local/dashcalc/dashcalc.py
```
As of this writing, the script takes about two minutes to run on a development server. It always analyzes data for the three-month period preceding the month in which it is run, and updates the dashboard data for the month preceding the month in which it is run.

## Logging

dashcalc creates one log file each month at /usr/local/var/log/dashcalc/dashcalc-yyyy-mm.log (if it has write access to this directory). During the month, it appends one line to this file for each run. The line gives the run ending date and time, the URL of the DHIS 2 system accessed, the time it took to execute the script in hours:minutes:seconds, and the count of data values imported, updated, and ignored. (The ignored count will be nonzero if the DHIS2 instance does not implement all of the data elements that dashcalc could output to. Otherwise it should be zero.) For example:

```
2018-07-10 12:28:19.854 https://test.dhis2.org/dhis 0:02:11 imported: 0, updated: 10068, ignored: 0
```
Because so little is logged, there should not be any need to delete old logs to save disk space.

If all the previous month's event data are there on the first of the next month and don't change, then you should see all the values 'imported' on the first run of the month, and on subsequent runs in in the same month you should see that number 'updated', as in the example above.

If dashcalc is successful, it prints nothing to the console. If something is printed, this means an unexpected error.