
Automated Trader for NSE
=================================

**Automated Trader for NSE** software is for trading the signals provided by **The Portfolio Trader**'s [NSE Trades](http://www.theportfoliotrader.com/nse-trading/). The software is provided **FREE OF COST**.

The software comes with:

1. Host of simplified features for trading with [Interactive Brokers](http://www.interactiverbrokers.com) via IB Gateway api connectivity
2. One click process for downloading, processing, placing and reporting of **The Portfolio Trader**'s [NSE Trades](http://www.theportfoliotrader.com/nse-trading/) (activation license key required)
3. Set and forget hands-free feature for performing the one-click process automatically everyday at a designated time [*disabled feature*]

Requirements:

* Windows operating systems ( XP or higher)
* .NET Environment (usually Win7 onwards the operating systems comes pre-loaded with .NET environment)
* stable Internet connection
* Account with Interactive Brokers for trading
* Subscription to **The Portfolio Trader**'s [NSE Trades](http://www.theportfoliotrader.com/nse-trading/) (_required only if you wish to activate **Auto Trade** feature_)

##Features
----------


### Interactive Brokers (IB) connectivity
* **Connection**
    * Connection status indicator
    * Connect to IB Gateway by setting IP address, log level, port number and client id including Connect and Disconnect buttons
    * Log: Server logs, Error logs, Clear error log button
 ![Connection Tab](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/tabs_connection.png)

    
* **Account** 
    * Account number indicator
    * Last sync time indicator
    * Subscribe, Unsubscribe and Clear Account Summary buttons
    * Summary and Portfolio tabs
    * Close Position by right-click on Portfolio
![Connection Tab](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/tabs_account.png)

* **Order**
    * Ticker description and Order description (including extra Ticker attributes and Order attributes)
    * What-If, Place Orders, GLOBAL CANCEL, Clear Orders buttons
    * Next Order-ID in-sync with IB Gateway
    * Open Orders and Order Status tab
    * Cancel Order by right-click on Open Orders
 ![Connection Tab](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/tab_orders.png)

* **Executions**
    * Executions request settings
    * Request Executions and Clear Executions button
    * Reports tab
 ![Connection Tab](https://github.com/virusme/Automated-Trader-for-NSE/blob/master/screenshots/tabs_executions.png)
    
* **Settings**
   * All settings i.e. connection, ticker and order settings saved in an XML file (ibSet.xml)
   * Every time the application loads, it will retrieve settings from the settings XML file

* **In-Sync**
   *  Always in-sync with IB Gateway i.e. whenever IB Gateway delivers data, all logs, account summary, portfolio changes, order status changes are updated


###Auto Trade