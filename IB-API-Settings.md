IB API Settings
-----------------
To connect to IB Gateway or Trader Workstation via the IB API you will have to change the settings on the IB Gateway or Trader Workstation to enable connectivity. Below steps will demonstrate how to change these settings.
* Access the **settings**
  * If you are using **IB Gateway**, go to **configure** --> **settings** as shown in the figure below:
    ![IB_gateway_api](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/IB_settings.png)
  
  * If you are using **IB Trader Workstation**, go to **File** --> **Configuration Settings** as shown in the figure below:
   ![IB_tws_api](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/IB_TWS_config.png)
 

* Access **API settings** as shown in the figure below:
  ![IB_gateway_api_2](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/IB_API.png)

* Make changes to **API settings**
  * **Read only API** : unchecked
  * **Socket Port**: set this to 4001 or 5001. This is socket port number should be used as the _Port number_ in the [connecting to IB Gateway](#connect_to_ib_gateway)
  * **Logging level**: Detail
  * Rest of the settings can remain as is or you can customise it further if you wish to
   
     ![IB_gateway_api_3](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/IB_API_set1.png)

   * **Allow connections to localhost only**: You can keep this unchecked or checked depending on your need. If you do not intend to connect to gateway from another computer then keep this checked.

       ![IB_gateway_api_3](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/IB_API_set2.png)
  
* Click **Apply**