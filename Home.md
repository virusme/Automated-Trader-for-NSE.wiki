

Automated Trader for NSE
=================================

**Automated Trader for NSE** software is for trading the signals provided by **The Portfolio Trader**'s [NSE Trades](http://www.theportfoliotrader.com/nse-trading/). The software is provided **FREE OF COST**.

**The software comes with**:

* Host of simplified features for trading with [Interactive Brokers](http://www.interactiverbrokers.com) via IB Gateway api connectivity
* One click process for downloading, processing, placing and reporting of **The Portfolio Trader**'s [NSE Trades](http://www.theportfoliotrader.com/nse-trading/) (activation license key required)
* Set and forget hands-free feature for performing the one-click process automatically everyday at a designated time [*disabled feature*]

**Requirements**:

* Windows operating systems ( XP or higher)
* .NET Environment (usually Win7 onwards the operating systems comes pre-loaded with .NET environment)
* stable Internet connection (minimum speed 500kbps)
* Account with [Interactive Brokers](http://www.interactivebrokers.com) for trading
* [Interactive Brokers Trader Workstation or Gateway](https://www.interactivebrokers.com/en/index.php?f=14099#tws-software)
* Subscription to **The Portfolio Trader**'s [NSE Trades](http://www.theportfoliotrader.com/nse-trading/) (_required only if you wish to activate **Auto Trade** feature_)

**Download**:
Visit [Automated Trader for NSE](http://www.theportfoliotrader.com/downloads/automated-trader-for-nse/) to download this software.

> **Note**:
> * Please use a valid email address while registering to download the software.
> * License key will be generated and emailed to your email address. You will have to input this license key when prompted during the first run.
> * The software is made available with single-computer license i.e. locked to one computer.
> * In case you want to run this software on multiple computers increase the number of license's required during the registration process or contact info@theportfoliotrader.com for assistance.


Table of Contents
---------------------
[TOC]


##Architecture
-----------------
The architecture of this software is presented in the figure below:
![Automated Trader for NSE](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/AutomatedTrader_Diagram.png)


##Features
----------


### Interactive Brokers (IB) connectivity
* **Connection**
    * Connection status indicator
    * Connect to IB Gateway by setting IP address, log level, port number and client id including Connect and Disconnect buttons
    * Log: Server logs, Error logs, Clear error log button
 ![Connection](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/tabs_connection.png)

>**Note**:
>* Server and error logs provide a log of IB server requests and any error reports that IB Server reports or that arise due to connection with IB Server
> ![servererr](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/2_servererrlogs.png)
    
* **Account** 
    * Account number indicator
    * Last sync time indicator
    * Subscribe, Unsubscribe and Clear Account Summary buttons
    * Summary and Portfolio tabs
    * Close Position by right-click on Portfolio
![Account](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/tabs_account.png)

* **Order**
    * Ticker description and Order description (including extra Ticker attributes and Order attributes)
    * What-If, Place Orders, GLOBAL CANCEL, Clear Orders buttons
    * Next Order-ID in-sync with IB Gateway
    * Open Orders and Order Status tab
    * Cancel Order by right-click on Open Orders
 ![Orders](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/tab_orders.png)

* **Executions**
    * Executions request settings
    * Request Executions and Clear Executions button
    * Reports tab
 ![Executions](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/tabs_executions.png)
    
* **Settings**
   * All settings i.e. connection, ticker and order settings saved in an XML file (ibSet.xml)
   * Every time the application loads, it will retrieve settings from the settings XML file

* **In-Sync**
   *  Always in-sync with IB Gateway i.e. whenever IB Gateway delivers data, all logs, account summary, portfolio changes, order status changes are updated


###Auto Trade
* **Trade Settings**
   * Set paths for downloaded files
   * Manage your trade details such as exchange, position size, margin, etc.
   
* **The Portfolio Trader Login**
    * Your login details for **The Portfolio Trader**'s [NSE Trades](http://www.theportfoliotrader.com/nse-trading/)
    * Stored locally, in your computer, using strong encryption
    
* **Report Settings**
    * Set your to and from email and its mail settings for report delivery
    * Stored locally, in your computer, using strong encryption
    
* **Process**
    * One-Click processing for downloading, order management, placing orders and report generation

* **Orders, Log Diary and Log**
	* List of day's orders and log diary of orders
	* Process log to keep you up-to-date on the current process
 
 ![Auto Trader](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/tab_autotrade.png)

## How To

### Install
* Well, there is nothing to install!
* You will download a **.zip** from the [download area](#download)
* Extract the **.zip** file to your chosen location, a new folder titled **TPT Automated Trader** will be created. For example, I have extracted the **.zip** to **D:\** drive
![first_open](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/firstrun_open.png)

### First Run
* Double click on **TradingAutomation.exe**
* Enter license key when prompted

![license_key](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/firstrun_key_2.png)

>**Note**:
> * License keys are emailed to your email address when you downloaded the software.
> * It is not mandatory to input the license key. However, **Auto Trade** facility will be only be activated for valid licenses. In case of invalid license key, you will have access to all other facility i.e. Interactive Brokers Gateway interface, but not **Auto Trade**. You will have the option of activating **Auto Trade** using **Activate Auto Trade** button on the **Connection** tab.

### Connect to IB gateway
* Go to **Connection** tab
* Click **Connect** (usually the default setting provided will work, unless IB TWS/Gateway API settings are different to default setting)

![connect](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/2_connect.png)

>**Note**:
> * IB Trader Workstation is a full-featured trading platform, it requires lots of memory and needs restart every 24 hours. Whereas IB Gateway is headless (no user-interface) connectivity to IB servers, it requires minimal memory and does not need restarts that often.
> * To use with Automated Trader for NSE, I recommend IB Gateway because it is light-weight and does not need restarts
> * IB TWS/Gateway API settings??
 
### Subscribe to account information
* Go to **Account** tab
* Click **Subscribe**

![account](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/2_acct_subscribe.png)

### Close open positions
* Go to **Account** --> **Portfolio** tab
* Right-click on the open position that you intend to close
* Click **Close Position**

![closepos](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/2_portfolio_closepos.png)


### Place or modify orders
* Go to **Orders** tab
* Click **Place/Modify Order**
* A pop dialog opens up where you can enter your order details and click **Place/Modify Order**

![placeorder](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/2_place_orders.png)

#### Changing extended ticker attributes
* Go to **Orders** --> **Place/Modify Order**
* Click **Ext. Ticker Attr.**
* Make changes and click **Apply**

![placeorder_extticker](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/2_place_orders_extticker.png)


#### Changing extended order attributes
* Go to **Orders** --> **Place/Modify Order**
* Click **Ext. Order Attr.**
* Make changes and click **Apply**

![placeorder_extorder](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/2_place_orders_extorder.png)


>**Note**:
>* Default settings work fine for day orders
>* Everytime **Apply** is clicked, the settings are saved automatically for future use
>* **GLOBAL CANCEL** cancels all open orders in one go.


### Cancel orders
* Go to **Orders** --> **Open Orders** tab
* Right click on the order that you wish to cancel and select **Cancel Order**

![placeorder_cancel](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/2_place_orders_cancel.png)

### Check executions
* Go to **Executions** tab
* Click **Request Executions**
* In case, you want to retreive the execution report of a particular order, use the form provided to fill in the details before clicking **Request Executions**

![reqexe](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/2_reqexecutions.png)

>**Note**:
>* Interactive Brokers provide execution report for the day (24 hours) and the **Report** table is always in-sync with IB data. Therefore, in most cases you will rarely have to **Request Executions** as they are delivered to this software as and when IB reports it.

### Auto Trade: Set Trade Settings


### Auto Trade: Set TPT Settings


### Auto Trade: Set Report Settings


### Auto Trade:  One-Click Process



Support
---------
Contact info@theportfoliotrader.com for assistance or if you have any queries


License
----------
All the computer programs and software are supplied with the explicit understanding that they are to be used for personal purposes only. It is expressly prohibited to use the software by any organisation, firm, Limited Liability Company or Private Limited company.

By downloading or using the programs, you acknowledge acceptance of the following DISCLAIMER OF WARRANTY:

DISCLAIMER OF WARRANTY

ALL THE COMPUTER PROGRAMS AND SOFTWARE ARE PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND. WE MAKE NO WARRANTIES, EXPRESS OR IMPLIED, THAT THEY ARE FREE OF ERROR, OR ARE CONSISTENT WITH ANY PARTICULAR STANDARD OF MERCHANTABILITY, OR THAT THEY WILL MEET YOUR REQUIREMENTS FOR ANY PARTICULAR APPLICATION. THEY SHOULD NOT BE RELIED ON FOR SOLVING A PROBLEM WHOSE INCORRECT SOLUTION COULD RESULT IN INJURY TO A PERSON OR LOSS OF PROPERTY. IF YOU DO USE THEM IN SUCH A MANNER, IT IS AT YOUR OWN RISK. THE AUTHOR AND PUBLISHER DISCLAIM ALL LIABILITY FOR DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES RESULTING FROM YOUR USE OF THE PROGRAMS.

###Interactive Brokers API
C# API is provided by [Interactive Brokers](http://www.interactivebrokers.com). Please refer to [Interactive Brokers](http://www.interactivebrokers.com) for any licensing terms and conditions of their API.

**DISCLAIMER**: Automated Trader for NSE software is not approved by [Interactive Brokers](http:www.interactivebrokers.com) or any of its affiliates. 



Risk Disclosure Statement
-------------------------------
THE RISK OF LOSS IN TRADING SECURITIES AND LEVERAGED INSTRUMENTS CAN BE SUBSTANTIAL. YOU SHOULD THEREFORE CAREFULLY CONSIDER YOUR OBJECTIVES, FINANCIAL SITUATION, NEEDS AND ANY OTHER PERSONAL CIRCUMSTANCES TO DETERMINE WHETHER SUCH TRADING IS SUITABLE FOR YOU.

HIGH LEVERAGE OF LEVERAGE IS OFTEN OBTAINABLE. YOU SHOULD BE AWARE THAT THE USE OF LEVERAGE CAN LEAD TO LARGE LOSSES AS WELL AS GAINS.

THIS BRIEF STATEMENT CANNOT DISCLOSE ALL OF THE RISKS AND OTHER SIGNIFICANT ASPECTS OF SECURITIES AND DERIVATIVES MARKETS. THEREFORE, YOU SHOULD CONSULT YOUR FINANCIAL ADVISOR OR ACCOUNTANT TO DETERMINE WHETHER TRADING IN SECURITES AND DERIVATIVES PRODUCTS IS APPROPRIATE FOR YOU IN LIGHT OF YOUR FINANCIAL CIRCUMSTANCES.

