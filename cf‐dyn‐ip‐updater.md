This is the main program.  It will do the IP check and updates to CloudFlare.  
It is recommended to set the main program permissions to 'chmod 750' to prevent unauthorized users from running the command and possibly getting your Cloudflare API Token.

Possible switches:
* -h or --help:  Print the help message
* -q or --query:  Display Cloudflare zone ids for use in config file
* -s or --service:  Use this if you are running this as a service
* -c:<filename> or --config:<filename>:  This will use an alternate configuration file.  If omitted the default config file cfauth.ini will be used.

The query tool will print your zone info to the screen.  At the end of the query it also outputs the `zone_id` and `record_id` lines so you can copy and paste them into your cfauth.ini file. If you have any additional DNS records that have IPs that need to be updated you need to find the record ID associated with the record to update in the query output and add that record ID into the `custom_id` section for that zone in `cfauth.ini`.  In order for the query to work you must have a bearer_token configured in the `[zone_X]` section of the cfauth.ini file.  You must have `[zone_X]` configurations for each separate bearer_token for the query to work properly for multiple tokens.

The service switch will run the tool in an infinite loop. The IP check will be done every `time_wait` seconds as configured in the `cfauth.ini` file. If the `time_wait` is not configured the default of 300 seconds (5 minutes) is used. If you are running the tool as a service it is recommended to get a whatismyip API token to prevent your queries from being rate limited or blocked or set the `time_wait` to no more than 1800 seconds (30 minutes).