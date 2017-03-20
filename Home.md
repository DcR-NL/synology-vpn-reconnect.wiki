I noticed my VPN sometimes stopped responding (403 errors outbound, etc). So I made a 'simple' bash script. This script is tested on DSM 6.0.2-8451 Update 4 in combination with the OpenVPN protocol, but should also work on DSM 6.1+. 

This script works fine with sudo-enabled users (admin by default) from the command line, but will you will need to set the user to 'root' when running as scheduled task (see step 5 of the installation) since sudo requires you to re-enter your password on every run!

First the usual notice: **USE AT YOUR OWN RISK.** Also - especially for the people coming from search engines - please read this  [Synology forum disclaimer](https://forum.synology.com/enu/viewtopic.php?f=31&t=409).

# Script flow (simplified)
1. Check is tun0 present with hw-address 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00
1. If not present, assume VPN down, reconnect VPN _(END OF SCRIPT)_
1. If present, assume OK, and continue
1. Request current remote IP by querying ipinfo.io/ip (the IP of outbound requests, should be my VPN IP)
1. Request real remote IP by querying the domain that points to my NAS (my domain points to my real remote IP, thanks to my dynamic dns)
1. Check if both received IPs are valid IPs
1. If one IP isn't a valid IP format, assume connection/VPN failure, reconnect VPN _(END OF SCRIPT)_
1. If both IPs parse fine, assume OK, continue script
1. Compare IPs
1. If the IPs are the same, assume VPN down, reconnect VPN _(END OF SCRIPT)_
1. If the IPs are different, assume OK, continue script
1. Perform http request(s) (URLs declared in the _http_status_check_urls_ array)
1. If at least one of the http status codes equal to the codes defined in the _http_status_check_accepted_codes_ array, assume VPN is running fine _(END OF SCRIPT)_
1. If all of the http status codes aren't equal to any of the defined status codes, assume VPN is down, reconnect VPN _(END OF SCRIPT)_

# Installation
1. Copy or download the script from this repository (_vpn.sh_).
1. Place script on your nas (for example /volume1/other/vpn.sh) and add execution rights to user with sudo rights (admin by default).
1. Replace these variables inside the script:
    * _domain_ - OPTIONAL - enter your domain. Or remove this variable if you don't own one.
    * _syn_conf_id_ - VALUE REQUIRED - enter your VPN id. You can find the value here:
        * For OpenVPN, SSH to here: /usr/syno/etc/synovpnclient/openvpn/ovpnclient.conf
        * For L2TP, SSH to here: /usr/syno/etc/synovpnclient/l2tp/l2tpclient.conf (NOT TESTED!)
    * _syn_conf_name_ - VALUE REQUIRED - enter your VPN conf name (see previous variable, these files contain the value)
    * _syn_protocol_ - VALUE REQUIRED - enter the protocol (see syn_conf_id variable, these files contain the value)
    * _timeout_seconds_ - VALUE REQUIRED - limit the amount of time to perform web requests
    * _http_status_check_urls_ - MAY BE EMPTY OR DEFAULT - array containing http request URLs which should return a status code defined in the array below (indication the VPN is still working fine). Please define multiple URLs; respect the hosts. Or to skip this check, leave empty like this: _http_status_check_urls=()_
    * _http_status_check_accepted_codes_ - MAY BE EMPTY OR DEFAULT - array containing accepted http status codes (see: Wiki HTTP codes)
    * _log_to_file_ - VALUE REQUIRED - enabled by default (set to false to not log to a file)
    * _log_filename_ - VALUE REQUIRED IF log_to_file=true - filename of the log
    * _log_size_limit_bytes_ - VALUE REQUIRED IF log_to_file=true - log filesize limit in bytes (500KB by default)
    * _test_run_ - VALUE REQUIRED - disabled by default (set to true if you want to run/test the script without really killing and reconnecting the VPN)
1.  (Optional) Test the scrip manually, to verify it's running fine.
    * One time while being connected to the VPN
    * And one time without being connected to the VPN.
1. Create a new Scheduled Task (Task Scheduler inside the DSM settings)
    * Under General; select the 'root' user.
    * Under Schedule; select 'Daily and 'Every 30 minutes'.
    * Under Task settings; enter the path to the script (for example /volume1/other/vpn.sh)

# Changelog
### Version 0.9.2:
* [Bug] Will prompt for sudo password when running without elevation (instead of first failing to create the log file and not recovering)
### Version 0.9.1:
* [Improvement] Better handling of resolving current script location for the purpose of logging to a file (introduced in the previous version)
### Version 0.9.0:
* [New] Ability to log output to a file. Enabled by default; file will be purged when size grows past 500KB. Please consider the new variables ([i]log_to_file[/i], [i]log_filename[/i] and [i]log_size_limit_bytes[/i]) when updating
* [New] Ability to test run the script. When enabled, the script won't really touch the current VPN connection (kill, connect etc). Disabled by default.  New variable: [i]test_run[/i]
### Version 0.8.1:
* [New] Check if current user is allowed to use temporary privilege elevation (sudo) 
### Version 0.8:
* [New] Randomise the order of the HTTP status code URLS on every run
* [New] Skip IP check if domain variable missing/empty 
* [New] Skip HTTP status code check if there are no URLs defined 
* [Improvement] Improved the logging a little bit (WARN and INFO separation)
* [Improvement] Little code refactoring (hopefully I haven't broken anything this time around :))
### Version 0.7:
* [New] It's now possible to define multiple http status codes to check against. See array [i]http_status_check_accepted_codes[/i]; assumes status 200 if non provided variable missing/empty 
* [Notice] The variable [i]http_code_check_urls[/i] has been renamed to [i]http_status_check_urls[/i]
### Version 0.6.1:
* [Bug] Fixed not reconnecting the VPN when all the URLs return something different than 200
### Version 0.6:
* [New] Stops checking the HTTP status codes if one 200 is detected (no unnecessary spamming if using many URLs)
* [New] Echo date-time at the start of the script
* [Improvement] Script uses exit status code of the reconnect command, if a reconnect is triggered
* [Improvement] Checks declared in their own function
* [Improvement] Little code refactoring
### Version 0.5.1:
* [Improvement] Some typos
### Version 0.5:
* [New] It's now possible to declare multiple URLs to check for HTTP status 200. If one returns 200, the script will assume OK. No more VPN down assumptions because a single (external) host is down.
* [Improvement] Little code refactoring
### Version 0.4:
* [Bug] Fixed creating new tun(x) interface every time we reconnect the VPN.
* [Bug] Fixed HTTP status code parsing in curl statement
### Version 0.3:
* [New] IP check now also validates received IP
* [Improvement] Tun0 check before IP check 
* [Improvement] Code refactoring
### Version 0.2:
* [New] Added configuration variables