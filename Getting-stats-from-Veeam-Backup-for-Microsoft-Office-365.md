The script can be downloaded from [GitHub](https://github.com/TheMadVanguard/Grafana_Stuff/blob/master/Veeam/Office_365/veeam_office365.sh) it needs a little bit tweaking prior to running it.  

The script gathers the following information:
>* Number of Licensed Users
>* Number of new Users recently added to VBO
>* Total number of threads of the Proxies
>* Total number of objects processed in the backups
>* Summary of the latest Backup status – by job
>* Summary of the latest restoration – by job and by component
>* Statistics on reading and writing in MB/s – per job
>* Statistics on information processed in MB/s and data written in MB – per job
>* Statistics on the time it has taken each Backup – per job
>* Summary table with the status of each Backup – by job
>* Summary table with the consumption of each Backup Repository
>* Summary table with the consumption of each Object Storage
>* Disk Capacity Meter for each Backup Repository
>* Disk Capacity Meter for each Object Storage

Before you you start you'll need to install jq 
```sh
sudo apt install jq
```
Now we need to edit lines from 24 to 34
![](https://www.jayp.io/wp-content/uploads/2020/05/Lines_to_edit.png)
Once completed we can make the script executable:
```sh
chmod +x veeam_office365.sh
```
You can run the script now to test it's working, you should see something like the below repeated a few times:
![](https://www.jayp.io/wp-content/uploads/2020/05/Script_Output.png)
Now we have to schedule the script to launch automatically, we will use crontab -e to add it to cron, you'll need to define your path:
```sh
*/30 * *  * * /opt/scripts/veeam_office365.sh >> /var/log/veeamvbo.log 2>&1
```