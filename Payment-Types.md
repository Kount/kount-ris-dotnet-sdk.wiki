The *Kount RIS Dotnet SDK* defines a group of objects representing various payment types. Using those payment types with the `Request.SetPayment(...)` method automatically sets the required `PTYP` parameter and other parameters corresponding to the selected payment type.

Supported payment types:
* Credit card         - `CardType = "CARD"`
* The check           - `ChekType = "CHEK"`
* Gift card           - `GiftCardType = "GIFT"` 
* Google              - `GoogType = "GOOG"` 
* Green Dot MoneyPak  - `GdmpType = "GDMP"`  
* Paypal              - `PyplType = "PYPL"`

There are also several "system" payment types:
* No payment type     - `NoneType = "NONE"`
* Bill me later       - `BlmlType = "BLML"`
