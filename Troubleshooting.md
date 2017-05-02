RIS Warning and Error Codes
---------------------------

| RIS Response | Warning/Error Label      | Brief Description                                                     |
| Keys         |                          |                                                                       |
|:-------------|:-------------------------|:----------------------------------------------------------------------|
|201	| MISSING_VERS	|Missing version of Kount, this is built into SDK but must be supplied by merchant if not using the SDK            |
|202	| MISSING_MODE	|The mode type for post is missing Refer to Risk Inquiry Service Modes section of this document                    |
|203	| MISSING_MERC	|The six digit Merchant ID was not sent                                                                            |
|204	| MISSING_SESS	|The unique session ID was not sent                                                                                |
|205	| MISSING_TRAN	|Transaction ID number                                                                                             |
|211	| MISSING_CURR	|The currency was missing in the RIS submission                                                                    |
|212	| MISSING_TOTL	|The total amount was missing                                                                                      |
|221	| MISSING_EMAL	|The email address was missing                                                                                     |
|222	| MISSING_ANID	|For MODE=P RIS inqueries the caller ID is missing                                                                 |
|223	| MISSING_SITE	|The website identifier that was created in the Agent Web Console (’DEFAULT’ is the default website ID) is missing |
|231	| MISSING_PTYP	|The payment type is missing. Refer to the RIS Payment Types section of this document for details                  |
|232	| MISSING_CARD 	|The credit card information is missing                                                                            |
|233	| MISSING_MICR	|Missing Magnetic Ink Character Recognition string                                                                 |
|234	| MISSING_PYPL	|The PayPal Payer ID is missing                                                                                    |
|235	| MISSING_PTOK 	|The payment token is missing. Refer to the RIS Payment Types section of this document for details                 |
|241	| MISSING_IPAD	|The IP address is missing                                                                                         |
|251	| MISSING_MACK 	|The merchant acknowledgement is missing                                                                           |
|261	| MISSING_POST 	|The RIS query submitted to Kount contained no data                                                                |