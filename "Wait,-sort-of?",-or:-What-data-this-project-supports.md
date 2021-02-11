

This is, first and foremost, for _my own use._ It supports a **minimal subset** of JSON Resume, because I only needed it to.

Currently this project will accept these fields of the standard JSON Resume schema (version 0.8.0 at the time of writing):

| Section | Fields |
| --- | --- |
| `basics` | `name`, `label`, `email`, `phone`[¹], `website`, `location.address`,[²] `location.postalCode`, `location.city`, `location.countryCode`, `location.region`, `profiles[].network`, `profiles[].username`, `profiles[].url` |
| `work[]` | `company`, `position`, `startDate`,` endDate`, `summary` |
| `volunteer[]` | `organization`, `position`, `startDate`, `endDate`, `summary` |
| `education[]` | `institution`, `area`, `studyType`, `startDate`, `endDate`, `courses` |
| `skills[]` | `name`, `keywords`

[¹] Not included by default                                                            
[²] Not shown by default
