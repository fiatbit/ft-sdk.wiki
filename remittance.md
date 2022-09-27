
---
## 5.1 A list of receive currencies, and a list of countries supported by receive currency

BASIC

**Path:** /v1/openapi/remittance/getCurrencyCountry

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/x-www-form-urlencoded | YES |  |



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| currencies | array | receive currencies<br><p><br>eg: ["JPY", "HKD"] |
| &ensp;&ensp;&#124;─ | string |  |
| currencyCountriesMap | object | countries supported by receive currency<br><p><br>eg: ["JPY": ["JP"]] |
| &ensp;&ensp;&#124;─key | array |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─ | string |  |

**Response Demo:**

```json
{
  "currencies": [
    ""
  ],
  "currencyCountriesMap": {
    "": [
      ""
    ]
  }
}
```




---
## 5.2 Get bank list

BASIC

**Path:** /v1/openapi/remittance/getBankList

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| currency | string | eg: "JP" |
| country | string | eg: "JP" |
| pageNum | integer |  |
| pageSize | integer |  |

**Request Demo:**

```json
{
  "currency": "",
  "country": "",
  "pageNum": 0,
  "pageSize": 0
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| page | object |  |
| &ensp;&ensp;&#124;─pageNum | integer | 开始页码<br><p><br>default: 1 |
| &ensp;&ensp;&#124;─pageSize | integer | 每页条数<br><p><br>default: 10 |
| &ensp;&ensp;&#124;─total | integer | 总条数 |
| &ensp;&ensp;&#124;─pages | integer | 总页数 |
| &ensp;&ensp;&#124;─nextPage | integer | 下一页 |
| &ensp;&ensp;&#124;─prePage | integer | 上一页 |
| list | array |  |
| &ensp;&ensp;&#124;─ | object |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─locationId | string | bank location id<br><p><br>eg: "3383" |
| &ensp;&ensp;&ensp;&ensp;&#124;─bankId | string | eg: "3383" |
| &ensp;&ensp;&ensp;&ensp;&#124;─bankName | string | eg: "Gunma Bank" |
| &ensp;&ensp;&ensp;&ensp;&#124;─bankBranch | string | bank branch name<br><p><br>eg: "Japan Gunma Bank" |
| &ensp;&ensp;&ensp;&ensp;&#124;─address | string | eg: "Japan Gunma Bank" |
| &ensp;&ensp;&ensp;&ensp;&#124;─city | string | eg: "Japan" |
| &ensp;&ensp;&ensp;&ensp;&#124;─currency | string | eg: "JPY" |
| &ensp;&ensp;&ensp;&ensp;&#124;─countryCode | string | eg: "JP" |

**Response Demo:**

```json
{
  "page": {
    "pageNum": 0,
    "pageSize": 0,
    "total": 0,
    "pages": 0,
    "nextPage": 0,
    "prePage": 0
  },
  "list": [
    {
      "locationId": "",
      "bankId": "",
      "bankName": "",
      "bankBranch": "",
      "address": "",
      "city": "",
      "currency": "",
      "countryCode": ""
    }
  ]
}
```




---
## 5.3 Calculate the exchange rate, without fee.

BASIC

**Path:** /v1/openapi/remittance/calculateExchangeRate

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| receiveCurrency | string |  |
| country | string |  |
| locationId | string | Bank location id<br><p><br>If null, system will give a default locationId of the receiveCurrency and country, but there may be a little different result;<br>Therefore, when the user select the payee, please send the locationId of the payee information.<br><p><br>eg: "3383" |

**Request Demo:**

```json
{
  "receiveCurrency": "",
  "country": "",
  "locationId": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| paymentCurrency | string |  |
| receiveCurrency | string |  |
| receiveAmount | string | eg: ?USD = ?JPY |
| timestamp | string |  |

**Response Demo:**

```json
{
  "paymentCurrency": "",
  "receiveCurrency": "",
  "receiveAmount": "",
  "timestamp": ""
}
```




---
## 5.4 Calculate the exchange rate.

BASIC

**Path:** /v1/openapi/remittance/calculateAmount

**Method:** POST

**Desc:**

 <p>
Due to exchange rate fluctuations, There may be a little different result in the actual order.

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| amount | string | amount or receiveAmount only one can be submitted |
| receiveAmount | string | amount or receiveAmount only one can be submitted |
| receiveCurrency | string |  |
| country | string |  |
| locationId | string | Bank location id<br><p><br>If null, system will give a default locationId of the receiveCurrency and country, but there may be a little different result;<br>Therefore, when the user select the payee, please send the locationId of the payee information.<br><p><br>eg: "3383" |

**Request Demo:**

```json
{
  "amount": "",
  "receiveAmount": "",
  "receiveCurrency": "",
  "country": "",
  "locationId": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| payAmount | number | pay amount, exclude fee |
| paymentCurrency | string |  |
| receiveAmount | number |  |
| receiveCurrency | string |  |
| fee | number |  |

**Response Demo:**

```json
{
  "payAmount": 0.0,
  "paymentCurrency": "",
  "receiveAmount": 0.0,
  "receiveCurrency": "",
  "fee": 0.0
}
```




---
## 5.5 The limit of the currency that can be exchanged at one time

BASIC

**Path:** /v1/openapi/remittance/getLimit

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| receiveCurrency | string | eg: "JPY" |
| country | string | eg: "JP" |

**Request Demo:**

```json
{
  "receiveCurrency": "",
  "country": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| singleMin | string | Min receive amount of single order<br><p><br>eg: "0.01" |
| singleMax | string | Max receive amount of single order<br><p><br>eg: "999999999999" |
| paySingleMax | string | Max payment amount of single order<br><p><br>eg: "5000" |

**Response Demo:**

```json
{
  "singleMin": "",
  "singleMax": "",
  "paySingleMax": ""
}
```




---
## 5.6 Get a list of fields required for payee information and payer information.

BASIC

**Path:** /v1/openapi/remittance/getRequiredField

**Method:** POST

**Desc:**

 <p>
Payer information is required for some currencies.
Fields required are varies by currency and country.
Therefore, when adding a payee or a payer, need to ensure that the fields required have values.

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| currency | string | eg: "JPY" |
| country | string | eg: "JP" |

**Request Demo:**

```json
{
  "currency": "",
  "country": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| requireSender | boolean | Whether payer information is required.<br><p><br>Payee information is required for some collection currencies.<br>If true, get the required fields according to senderOrderReceiver == 1. |
| requiredFields | array |  |
| &ensp;&ensp;&#124;─ | object |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─senderOrReceiver | integer | 1: sender, 2: receiver |
| &ensp;&ensp;&ensp;&ensp;&#124;─field | string | eg: "phone" |
| &ensp;&ensp;&ensp;&ensp;&#124;─required | integer | eg: 1 |
| &ensp;&ensp;&ensp;&ensp;&#124;─maxLength | integer | eg: 60 |

**Response Demo:**

```json
{
  "requireSender": false,
  "requiredFields": [
    {
      "senderOrReceiver": 0,
      "field": "",
      "required": 0,
      "maxLength": 0
    }
  ]
}
```




---
## 5.7 Get a list of saved payee information.

BASIC

**Path:** /v1/openapi/remittance/getReceiverInfo

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| currency | string | eg: "JPY" |
| country | string | eg: "JP" |

**Request Demo:**

```json
{
  "currency": "",
  "country": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| receivers | array | A list of saved payee information |
| &ensp;&ensp;&#124;─ | object |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─sn | string | Payee information sn. Generated by the system when creating. |
| &ensp;&ensp;&ensp;&ensp;&#124;─receiveCurrency | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─country | string | Account country |
| &ensp;&ensp;&ensp;&ensp;&#124;─surName | string | Last name |
| &ensp;&ensp;&ensp;&ensp;&#124;─givName | string | First name |
| &ensp;&ensp;&ensp;&ensp;&#124;─area | string | phone area code |
| &ensp;&ensp;&ensp;&ensp;&#124;─phone | string | phone number |
| &ensp;&ensp;&ensp;&ensp;&#124;─nationality | string | receiver nationality |
| &ensp;&ensp;&ensp;&ensp;&#124;─locationId | string | Bank location id |
| &ensp;&ensp;&ensp;&ensp;&#124;─bankId | string | eg: "3383" |
| &ensp;&ensp;&ensp;&ensp;&#124;─bankName | string | eg: "Gunma Bank" |
| &ensp;&ensp;&ensp;&ensp;&#124;─bankBranchCode | string | branch code BSB/IBAN etc. |
| &ensp;&ensp;&ensp;&ensp;&#124;─bankBranchName | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─accountNo | string | bank account |
| &ensp;&ensp;&ensp;&ensp;&#124;─accountType | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─bankMobile | string | Bank reserved mobile phone number |
| &ensp;&ensp;&ensp;&ensp;&#124;─idType | integer | type of certificate |
| &ensp;&ensp;&ensp;&ensp;&#124;─idNumber | string | ID number |
| &ensp;&ensp;&ensp;&ensp;&#124;─issueDate | string | Document issue date |
| &ensp;&ensp;&ensp;&ensp;&#124;─isExpireDateLongTerm | boolean |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─expireDate | string | Certificate validity |
| &ensp;&ensp;&ensp;&ensp;&#124;─licIssuAutho | string | Certificate issuing authority |
| &ensp;&ensp;&ensp;&ensp;&#124;─birthday | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─gender | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─states | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─city | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─address | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─zipCode | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─middleName | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─otherName | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─createTime | string |  |

**Response Demo:**

```json
{
  "receivers": [
    {
      "sn": "",
      "receiveCurrency": "",
      "country": "",
      "surName": "",
      "givName": "",
      "area": "",
      "phone": "",
      "nationality": "",
      "locationId": "",
      "bankId": "",
      "bankName": "",
      "bankBranchCode": "",
      "bankBranchName": "",
      "accountNo": "",
      "accountType": "",
      "bankMobile": "",
      "idType": 0,
      "idNumber": "",
      "issueDate": "",
      "isExpireDateLongTerm": false,
      "expireDate": "",
      "licIssuAutho": "",
      "birthday": "",
      "gender": "",
      "states": "",
      "city": "",
      "address": "",
      "zipCode": "",
      "middleName": "",
      "otherName": "",
      "createTime": ""
    }
  ]
}
```




---
## 5.8 Add payee information

BASIC

**Path:** /v1/openapi/remittance/addReceiver

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| currency | string | eg: "JP" |
| country | string | eg: "JP" |
| surName | string | Last name |
| givName | string | First name |
| area | string | phone area code<br><p><br>eg: "81" |
| phone | string | phone number<br><p><br>eg: "602776508" |
| nationality | string | receiver nationality |
| locationId | string | bank location id |
| bankId | string |  |
| bankName | string |  |
| bankBranchCode | string | branch code BSB/IBAN etc. |
| bankBranchName | string |  |
| accountNo | string | bank account |
| accountType | string |  |
| bankMobile | string | Bank reserved mobile phone number |
| idType | integer | type of certificate |
| idNumber | string | ID number |
| issueDate | string | Document issue date |
| isExpireDateLongTerm | boolean |  |
| expireDate | string | Certificate validity |
| licIssuAutho | string | Certificate issuing authority |
| birthday | string |  |
| gender | string | optional: "M", "F" |
| states | string |  |
| city | string |  |
| address | string |  |
| zipCode | string |  |
| middleName | string |  |
| otherName | string |  |
| remark | string | custom info<br><p><br>max length: 50 |

**Request Demo:**

```json
{
  "currency": "",
  "country": "",
  "surName": "",
  "givName": "",
  "area": "",
  "phone": "",
  "nationality": "",
  "locationId": "",
  "bankId": "",
  "bankName": "",
  "bankBranchCode": "",
  "bankBranchName": "",
  "accountNo": "",
  "accountType": "",
  "bankMobile": "",
  "idType": 0,
  "idNumber": "",
  "issueDate": "",
  "isExpireDateLongTerm": false,
  "expireDate": "",
  "licIssuAutho": "",
  "birthday": "",
  "gender": "",
  "states": "",
  "city": "",
  "address": "",
  "zipCode": "",
  "middleName": "",
  "otherName": "",
  "remark": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| sn | string | new payee information sn |

**Response Demo:**

```json
{
  "sn": ""
}
```




---
## 5.9 Modify payee information

BASIC

**Path:** /v1/openapi/remittance/modifyReceiver

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| sn | string | payee information sn |
| surName | string | Last name |
| givName | string | First name |
| area | string | phone area code<br><p><br>eg: "81" |
| phone | string | phone number<br><p><br>eg: "602776508" |
| nationality | string | receiver nationality |
| locationId | string | bank location id |
| bankId | string |  |
| bankName | string |  |
| bankBranchCode | string | branch code BSB/IBAN etc. |
| bankBranchName | string |  |
| accountNo | string | bank account |
| accountType | string |  |
| bankMobile | string | Bank reserved mobile phone number |
| idType | integer | type of certificate |
| idNumber | string | ID number |
| issueDate | string | Document issue date |
| isExpireDateLongTerm | boolean |  |
| expireDate | string | Certificate validity |
| licIssuAutho | string | Certificate issuing authority |
| birthday | string |  |
| gender | string | optional: "M", "F" |
| states | string |  |
| city | string |  |
| address | string |  |
| zipCode | string |  |
| middleName | string |  |
| otherName | string |  |
| remark | string | custom info<br><p><br>max length: 50 |

**Request Demo:**

```json
{
  "sn": "",
  "surName": "",
  "givName": "",
  "area": "",
  "phone": "",
  "nationality": "",
  "locationId": "",
  "bankId": "",
  "bankName": "",
  "bankBranchCode": "",
  "bankBranchName": "",
  "accountNo": "",
  "accountType": "",
  "bankMobile": "",
  "idType": 0,
  "idNumber": "",
  "issueDate": "",
  "isExpireDateLongTerm": false,
  "expireDate": "",
  "licIssuAutho": "",
  "birthday": "",
  "gender": "",
  "states": "",
  "city": "",
  "address": "",
  "zipCode": "",
  "middleName": "",
  "otherName": "",
  "remark": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |

**Response Demo:**

```json
{}
```




---
## 5.10 Delete payee information

BASIC

**Path:** /v1/openapi/remittance/delReceiver

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| sn | string |  |

**Request Demo:**

```json
{
  "sn": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |

**Response Demo:**

```json
{}
```




---
## 5.11 Get a list of saved payer information.

BASIC

**Path:** /v1/openapi/remittance/getSenderInfo

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| currency | string | eg: "JPY" |
| country | string | eg: "JP" |

**Request Demo:**

```json
{
  "currency": "",
  "country": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| senders | array | A list of saved payer information |
| &ensp;&ensp;&#124;─ | object |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─sn | string | Payer information sn. Generated by the system when creating. |
| &ensp;&ensp;&ensp;&ensp;&#124;─receiveCurrency | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─receiveCountry | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─surName | string | Last name |
| &ensp;&ensp;&ensp;&ensp;&#124;─givName | string | First name |
| &ensp;&ensp;&ensp;&ensp;&#124;─area | string | phone area code |
| &ensp;&ensp;&ensp;&ensp;&#124;─phone | string | phone number |
| &ensp;&ensp;&ensp;&ensp;&#124;─nationality | string | sender nationality |
| &ensp;&ensp;&ensp;&ensp;&#124;─country | string | remittance country |
| &ensp;&ensp;&ensp;&ensp;&#124;─states | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─city | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─address | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─zipCode | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─idType | integer | type of certificate |
| &ensp;&ensp;&ensp;&ensp;&#124;─idNumber | string | ID number |
| &ensp;&ensp;&ensp;&ensp;&#124;─issueDate | string | Document issue date |
| &ensp;&ensp;&ensp;&ensp;&#124;─isExpireDateLongTerm | boolean |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─expireDate | string | Certificate validity |
| &ensp;&ensp;&ensp;&ensp;&#124;─birthday | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─gender | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─email | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─accountNo | string | payer bank account |
| &ensp;&ensp;&ensp;&ensp;&#124;─createTime | string |  |

**Response Demo:**

```json
{
  "senders": [
    {
      "sn": "",
      "receiveCurrency": "",
      "receiveCountry": "",
      "surName": "",
      "givName": "",
      "area": "",
      "phone": "",
      "nationality": "",
      "country": "",
      "states": "",
      "city": "",
      "address": "",
      "zipCode": "",
      "idType": 0,
      "idNumber": "",
      "issueDate": "",
      "isExpireDateLongTerm": false,
      "expireDate": "",
      "birthday": "",
      "gender": "",
      "email": "",
      "accountNo": "",
      "createTime": ""
    }
  ]
}
```




---
## 5.12 Add payer information

BASIC

**Path:** /v1/openapi/remittance/addSender

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| receiveCurrency | string |  |
| receiveCountry | string |  |
| surName | string | Last name |
| givName | string | First name |
| area | string | phone area code |
| phone | string | phone number |
| nationality | string | sender nationality |
| country | string | remittance country |
| states | string |  |
| city | string |  |
| address | string |  |
| zipCode | string |  |
| idType | integer | type of certificate |
| idNumber | string | ID number |
| issueDate | string | Document issue date |
| isExpireDateLongTerm | boolean |  |
| expireDate | string | Certificate validity |
| birthday | string |  |
| gender | string | optional: "M", "F" |
| email | string |  |
| accountNo | string | payer bank account |
| remark | string | custom info<br><p><br>max length: 50 |

**Request Demo:**

```json
{
  "receiveCurrency": "",
  "receiveCountry": "",
  "surName": "",
  "givName": "",
  "area": "",
  "phone": "",
  "nationality": "",
  "country": "",
  "states": "",
  "city": "",
  "address": "",
  "zipCode": "",
  "idType": 0,
  "idNumber": "",
  "issueDate": "",
  "isExpireDateLongTerm": false,
  "expireDate": "",
  "birthday": "",
  "gender": "",
  "email": "",
  "accountNo": "",
  "remark": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| sn | string | new payer information sn |

**Response Demo:**

```json
{
  "sn": ""
}
```




---
## 5.13 Modify payer information

BASIC

**Path:** /v1/openapi/remittance/modifySender

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| sn | string | payer information sn |
| surName | string | Last name |
| givName | string | First name |
| area | string | phone area code |
| phone | string | phone number |
| nationality | string | sender nationality |
| country | string | remittance country |
| states | string |  |
| city | string |  |
| address | string |  |
| zipCode | string |  |
| idType | integer | type of certificate |
| idNumber | string | ID number |
| issueDate | string | Document issue date |
| isExpireDateLongTerm | boolean |  |
| expireDate | string | Certificate validity |
| birthday | string |  |
| gender | string | optional: "M", "F" |
| email | string |  |
| accountNo | string | payer bank account |
| remark | string | custom info<br><p><br>max length: 50 |

**Request Demo:**

```json
{
  "sn": "",
  "surName": "",
  "givName": "",
  "area": "",
  "phone": "",
  "nationality": "",
  "country": "",
  "states": "",
  "city": "",
  "address": "",
  "zipCode": "",
  "idType": 0,
  "idNumber": "",
  "issueDate": "",
  "isExpireDateLongTerm": false,
  "expireDate": "",
  "birthday": "",
  "gender": "",
  "email": "",
  "accountNo": "",
  "remark": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |

**Response Demo:**

```json
{}
```




---
## 5.14 Delete payer information

BASIC

**Path:** /v1/openapi/remittance/delSender

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| sn | string |  |

**Request Demo:**

```json
{
  "sn": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |

**Response Demo:**

```json
{}
```




---
## 5.15 Create order

BASIC

**Path:** /v1/openapi/remittance/createOrder

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| clientOrderSn | string | client order number<br><p><br>If there is a value, an order number is processed only once; otherwise, the system automatically generates an order number;<br><p><br>required: no<br>max: 32 |
| receiverSn | string | payee information sn |
| senderSn | string | payer information sn, if the payee information is required for the collection currency. |
| receiveAmount | number |  |
| receiveCurrency | string | eg: "JP" |
| country | string | eg: "JP" |

**Request Demo:**

```json
{
  "clientOrderSn": "",
  "receiverSn": "",
  "senderSn": "",
  "receiveAmount": 0.0,
  "receiveCurrency": "",
  "country": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| clientOrderSn | string |  |
| orderSn | string |  |
| country | string | "JP" |
| paymentAmount | number |  |
| paymentCurrency | string |  |
| receiveAmount | number |  |
| receiveCurrency | string |  |
| fee | number |  |
| status | integer |  |
| cancelTime | string |  |
| createTime | string |  |
| settleTime | string |  |

**Response Demo:**

```json
{
  "clientOrderSn": "",
  "orderSn": "",
  "country": "",
  "paymentAmount": 0.0,
  "paymentCurrency": "",
  "receiveAmount": 0.0,
  "receiveCurrency": "",
  "fee": 0.0,
  "status": 0,
  "cancelTime": "",
  "createTime": "",
  "settleTime": ""
}
```




---
## 5.16 Get order detail

BASIC

**Path:** /v1/openapi/remittance/getOrder

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| clientOrderSn | string | One of them must have a value |
| orderSn | string | One of them must have a value |

**Request Demo:**

```json
{
  "clientOrderSn": "",
  "orderSn": ""
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| clientOrderSn | string |  |
| orderSn | string |  |
| country | string | "JP" |
| paymentAmount | number |  |
| paymentCurrency | string |  |
| receiveAmount | number |  |
| receiveCurrency | string |  |
| fee | number |  |
| status | integer |  |
| cancelTime | string |  |
| createTime | string |  |
| settleTime | string |  |

**Response Demo:**

```json
{
  "clientOrderSn": "",
  "orderSn": "",
  "country": "",
  "paymentAmount": 0.0,
  "paymentCurrency": "",
  "receiveAmount": 0.0,
  "receiveCurrency": "",
  "fee": 0.0,
  "status": 0,
  "cancelTime": "",
  "createTime": "",
  "settleTime": ""
}
```




---
## 5.17 Get order list

BASIC

**Path:** /v1/openapi/remittance/getOrderList

**Method:** POST

REQUEST

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| Content-Type | application/json | YES |  |

**Request Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| status | integer |  |
| pageNum | integer |  |
| pageSize | integer |  |
| startTime | integer |  |
| endTime | integer |  |

**Request Demo:**

```json
{
  "status": 0,
  "pageNum": 0,
  "pageSize": 0,
  "startTime": 0,
  "endTime": 0
}
```



RESPONSE

**Headers:**

| name | value | required | desc |
| ------------ | ------------ | ------------ | ------------ |
| content-type | application/json;charset=UTF-8 | NO |  |

**Body:**

| name | type | desc |
| ------------ | ------------ | ------------ |
| page | object |  |
| &ensp;&ensp;&#124;─pageNum | integer | 开始页码<br><p><br>default: 1 |
| &ensp;&ensp;&#124;─pageSize | integer | 每页条数<br><p><br>default: 10 |
| &ensp;&ensp;&#124;─total | integer | 总条数 |
| &ensp;&ensp;&#124;─pages | integer | 总页数 |
| &ensp;&ensp;&#124;─nextPage | integer | 下一页 |
| &ensp;&ensp;&#124;─prePage | integer | 上一页 |
| list | array |  |
| &ensp;&ensp;&#124;─ | object |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─clientOrderSn | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─orderSn | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─country | string | "JP" |
| &ensp;&ensp;&ensp;&ensp;&#124;─paymentAmount | number |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─paymentCurrency | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─receiveAmount | number |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─receiveCurrency | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─fee | number |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─status | integer |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─cancelTime | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─createTime | string |  |
| &ensp;&ensp;&ensp;&ensp;&#124;─settleTime | string |  |

**Response Demo:**

```json
{
  "page": {
    "pageNum": 0,
    "pageSize": 0,
    "total": 0,
    "pages": 0,
    "nextPage": 0,
    "prePage": 0
  },
  "list": [
    {
      "clientOrderSn": "",
      "orderSn": "",
      "country": "",
      "paymentAmount": 0.0,
      "paymentCurrency": "",
      "receiveAmount": 0.0,
      "receiveCurrency": "",
      "fee": 0.0,
      "status": 0,
      "cancelTime": "",
      "createTime": "",
      "settleTime": ""
    }
  ]
}
```


