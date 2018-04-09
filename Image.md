# Metadata
Metadata may be added to an *image* by users with `EDIT` access to containing *dataset*.

The following metadata fields are currently recognized, and will be parsed and validated:
* `benign_malignant`
  * Allowed values: `
* `age`
  * Allowed values: any integer
  * Stored as: `meta.clinical.age_approx`
  * Note: this value will automatically rounded to 5-year intervals, to ensure data de-identification. However, the original value will continue to be stored internally as private metadata.
* `sex` (aliases: `gender`)
  * Allowed values: 