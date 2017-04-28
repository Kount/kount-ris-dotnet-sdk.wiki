In this section we will discuss SDK peculiarities in greater detail. Those include different request types, session-related parameters, as well as descriptions of the mandatory and most of the optional parameters. All SDK-supported parameters' documentation can be found at the [[Dotnet-doc pages|http://link.to.dotnet-doc/pages]].

A couple of SDK-related tools also are worth mentioning. Those are instruments for client data collection, network and request troubleshooting.

* [[Request types|Request-Types-and-Parameters#request-types]] -- all request types supported by the Kount RIS SDK and their designation
* [[Session-related parameters|Session-related parameters]] -- parameters used to track the changes for a given purchase
* [[List of supported payment types|Payment types]]
* [[Data Collector Tool|Data Collector]]
* [[Troubleshooting|Troubleshooting]]

## Payment token hashing

As of *SDK version 5.0.0* all payment tokens are hashed (one-way encryption) prior to being transmitted to Kount. Hence, no credit card numbers, Paypal payment IDs, Check numbers, Google Checkout IDs, Bill Me Later *IDs*, *Green Dot MoneyPak IDs*, or *gift card numbers* are transmitted in plain text. A new RIS input field, `LAST4`, has been introduced. This is required to be set when the payment type is **credit card** and is optional for all other payment types. The value of this field is the **last 4 numbers/characters** of the payment token. The SDK automatically sets this value prior to hashing the payment token for all payment types.

> :exclamation:
> When using the `Kount .NET SDK` all credit card information, by default, uses the `KHASH` encryption method
> where the credit card information is irreversibly hashed prior to transmission from the merchant to Kount.

    Output : BIN + 14 alpha-numeric characters.
    Example: "123456A12C34E56G7DFG"