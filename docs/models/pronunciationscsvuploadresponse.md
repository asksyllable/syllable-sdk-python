# PronunciationsCsvUploadResponse

Metadata and row warnings for an accepted pronunciations CSV upload.


## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `revision`                                                           | *int*                                                                | :heavy_check_mark:                                                   | N/A                                                                  |
| `hash`                                                               | *str*                                                                | :heavy_check_mark:                                                   | N/A                                                                  |
| `entries`                                                            | *int*                                                                | :heavy_check_mark:                                                   | N/A                                                                  |
| `uploaded_at`                                                        | [date](https://docs.python.org/3/library/datetime.html#date-objects) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `uploaded_by`                                                        | *str*                                                                | :heavy_check_mark:                                                   | N/A                                                                  |
| `warnings`                                                           | List[*str*]                                                          | :heavy_minus_sign:                                                   | Non-blocking CSV row warnings.                                       |