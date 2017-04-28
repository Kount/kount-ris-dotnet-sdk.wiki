### Feature description

The Data Collector process can be used to obtain data related to the device initiating the customer transaction. This process is transparent to the customer and sub second. The data collected is used in conjunction with the RIS data.

![data-collector](images/data-collector.png)

The following sequence describes the Data Collector process:
1. Customer browses to merchant order form page containing Data Collector code
2. Customer browser automatically requests redirect on the Data Collector element
3. Customer browser is redirected to Kount servers
4. Kount collects device attributes
5. Kount directs customer browser to display static image hosted by merchant

### Requirements
1. Port 443 must be available to post and receive data from Kount.
2. Merchant adds code to their checkout process.
    * HTML iframe:
        * The iframe should be placed on the order form page where the payment method or credit card information is requested, usually near the bottom of the page.
        * Server side code:
            * The server side code consists of a logo.htm and logo.gif server side executable scripts.
            * The path to the server side code must be a fully qualified path.
        * Code to create a unique session identifier:
            * When the form page is accessed, a session identifier must be created and stored to be used as the session identifier in the subsequent RIS post from the merchant to Kount. This identifier must be unique for at least 30 days and must be unique for every transaction submitted by each unique customer. If a single session ID were to be used on multiple transactions, those transactions would link together and erroneously affect the persona information and score.
3. Merchant supplies static image URL to Kount.
    * The static image can be an image that is currently being displayed on the page or Kount can provide an image if desired.
    * If the path or image requires change by the merchant subsequent to moving into production, Kount must be notified of the new path or filename to avoid possible failure.
