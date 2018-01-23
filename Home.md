Welcome to the ethos_rig_mon wiki!

# ethos_rig_mon
This is a monitoring script for ETHOS miners.  Many times one or all cards will stop hashing.  
This script will parse the miner hash file, and if 1 card or more are below the defined threshold, it will reboot the miner.

In addition to just checking the hash rate, it checks a public google DNS server, to do an internet connectivity check, so you don't
go into a reboot loop if your internet connection goes down.

Currently the script also does push notifications to the Pushover service.
