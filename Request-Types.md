Here we discuss the request types supported by the Kount RIS Java SDK and mandatory/optional parameters.

### Request types

There are two major `Request` types: `Inquiry` and `Update`. Their handling by the RIS service can be configured by setting the `MODE` parameter to the correct value.

`Inquiry` type should be used for initial registration of the purchase in the Kount system. It has four available values for the `MODE` parameter.

| `Inquiry MODE` | SDK Constant                    | Description                                         |
|:--------------:|:--------------------------------|:----------------------------------------------------|
| `Q`            | `InquiryType.ModeQ`             | Default inquiry mode, internet order type           |
| `P`            | `InquiryType.ModeP`             | Used to analyze a phone-received order              |
| `W`            | `InquiryType.ModeW`             | Kount Central full inquiry with returned thresholds |
| `J`            | `InquiryType.ModeJ`             | Kount Central fast inquiry with just thresholds     |

`Update` type should be used whenever there are changes to a given order and the merchant wants them reflected into the Kount system. `Update` has two available values for the `MODE` parameter.

| `Update MODE` | SDK Constant               | Description                                                      |
|:-------------:|:---------------------------|:-----------------------------------------------------------------|
| `U`           | `UpdateType.ModeU`         | Default update mode, only sends the update event                 |
| `X`           | `UpdateType.ModeX`         | Sends the update event and RIS service returns a status response |

### Mandatory parameters

| Parameter name | Setter                      | `Q`                | `P`                | `W`                | `J`                | `U`                | `X`                |
|:--------------:|:----------------------------|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|
| `MODE`         | `SetMode`                   | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | 
| `VERS`         | `SetVersion`                | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `MERC`         | `SetMerchantId`             | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `SITE`         | `SetWebsite`                | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |                    |
| `SESS`         | `SetSessionId`              | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    | :white_check_mark: | :white_check_mark: |
| `CURR`         | `SetCurrency`               | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |
| `TOTL`         | `SetTotl`                   | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |
| `CUSTOMER_ID`  | `SetKountCentralCustomerId` |                    |                    | :white_check_mark: | :white_check_mark: |                    |                    |
| `PTYP`         |                             | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |
| `IPAD`         | `SetIpAddress`              | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    |                    |
| `MACK`         | `SetMack`                   | :white_check_mark: | :white_check_mark: | :white_check_mark: |                    | :white_check_mark: | :white_check_mark: |
| `TRAN`         | `SetTransactionId`          |                    |                    |                    |                    | :white_check_mark: | :white_check_mark: |
| `PROD_TYPE`    |                             |                    |                    |                    |                    |                    |                    |
| `PROD_ITEM`    |                             |                    |                    |                    |                    |                    |                    |
| `PROD_QUANT`   |                             |                    |                    |                    |                    |                    |                    |
| `PROD_PRICE`   |                             |                    |                    |                    |                    |                    |                    |
| `ANID`         | `SetAnid`                   |                    | :white_check_mark: |                    |                    |                    |                    |
---