# SmsSetupOptions


## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `services`                                                                     | List[[models.SmsMessagingService](../models/smsmessagingservice.md)]           | :heavy_check_mark:                                                             | N/A                                                                            |
| `numbers`                                                                      | List[[models.SmsPhoneNumber](../models/smsphonenumber.md)]                     | :heavy_check_mark:                                                             | N/A                                                                            |
| `pending_purchase`                                                             | [OptionalNullable[models.SmsPendingPurchase]](../models/smspendingpurchase.md) | :heavy_minus_sign:                                                             | N/A                                                                            |