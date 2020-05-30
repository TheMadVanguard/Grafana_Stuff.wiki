You will need to edit the telegraf conf file to include the outputs and inputs listed [here](https://github.com/TheMadVanguard/Grafana_Stuff/blob/master/Veeam/B%26R/telegraf.conf)

what we are doing here is 
* Adding a command to run a PowerShell scrip, 
* Defining a name for Grafana to use,
* Setting a time interval and timeout,
* And setting the data format which Influx will look ingest.