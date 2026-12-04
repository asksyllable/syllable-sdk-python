# SmsSetupRequest


## Fields

| Field                                                          | Type                                                           | Required                                                       | Description                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `source`                                                       | [models.SourceEnum](../models/sourceenum.md)                   | :heavy_check_mark:                                             | N/A                                                            |
| `purchase_id`                                                  | *OptionalNullable[str]*                                        | :heavy_minus_sign:                                             | N/A                                                            |
| `purchase_action`                                              | [Optional[models.PurchaseAction]](../models/purchaseaction.md) | :heavy_minus_sign:                                             | N/A                                                            |
| `phone_number`                                                 | *OptionalNullable[str]*                                        | :heavy_minus_sign:                                             | N/A                                                            |
| `friendly_name`                                                | *Optional[str]*                                                | :heavy_minus_sign:                                             | N/A                                                            |
| `area_code`                                                    | *OptionalNullable[str]*                                        | :heavy_minus_sign:                                             | N/A                                                            |
| `messaging_service_sid`                                        | *str*                                                          | :heavy_check_mark:                                             | N/A                                                            |