Before we can generating some statics from Veeam we need to enable the REST API by going to "File > General options > REST API"  
![](https://www.jayp.io/wp-content/uploads/2020/05/Veeam_Settings.png)

Once enabled, we need to install a certificate, you can either use your own or a self signed certificate. 
![](https://www.jayp.io/wp-content/uploads/2020/05/API_Settings.png)

You'll now be able to navigate to the REST API site by navigating to https://127.0.0.1:4443/swagger/ui/index
![](https://www.jayp.io/wp-content/uploads/2020/05/REST_API_SITE.png)

Prior to gathering the stats, you'll need to ensure that 4443 is allowed through the windows firewall. 