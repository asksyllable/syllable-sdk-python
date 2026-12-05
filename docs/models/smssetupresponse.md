# SmsSetupResponse


## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `phone_number`                                                             | *str*                                                                      | :heavy_check_mark:                                                         | N/A                                                                        |
| `configuration_ready`                                                      | *Optional[bool]*                                                           | :heavy_minus_sign:                                                         | N/A                                                                        |
| `blocker`                                                                  | *OptionalNullable[str]*                                                    | :heavy_minus_sign:                                                         | N/A                                                                        |
| `setup_recovery`                                                           | [OptionalNullable[models.SmsSetupRecovery]](../models/smssetuprecovery.md) | :heavy_minus_sign:                                                         | N/A                                                                        |