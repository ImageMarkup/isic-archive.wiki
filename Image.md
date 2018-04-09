# Metadata
Metadata may be added to an *image* by users with `EDIT` access to containing *dataset*.

The following metadata fields are currently recognized, and will be parsed and validated:
* `benign_malignant`
  * Allowed values: `
* `age`
  * Allowed values:
    * any integer
    * `unknown`
  * Stored as: `meta.clinical.age_approx`
  * Note: this value will automatically rounded to 5-year intervals, to ensure data de-identification. However, the original value will continue to be stored internally as private metadata.
* `sex` (aliases: `gender`)
  * Allowed values:
    * `male` (aliases: `m`)
    * `female` (aliases: `f`)
    * `unknown`
  * Stored as: `meta.clinical.sex`
* `family_hx_mm` (aliases: `FamHxMM`)
  * Allowed values:
    * `true` (aliases: `yes`)
    * `false` (aliases: `no`)
    * `unknown`
  * Stored as: `meta.clinical.family_hx_mm`
* `personal_hx_mm`
  * Allowed values:
    * `true` (aliases: `yes`)
    * `false` (aliases: `no`)
    * `unknown`
  * Stored as: `meta.clinical.personal_hx_mm`
* `clin_size_long_diam_mm`
  * Allowed values:
    * floating-point value with units of `um`, `mm`, or `cm`
      * e.g. `4.5 mm`, or `1cm`
    * `unknown`
  * Stored as: `meta.clinical.clin_size_long_diam_mm`
* `melanocytic`
  * Allowed values:
    * `true` (aliases: `yes`)
    * `false` (aliases: `no`)
    * `unknown`
  * Stored as: `meta.clinical.melanocytic`
  * Note: `melanocytic diagnoses` are considered to be:
    * AIMP
    * melanoma
    * melanoma metastasis
    * nevus
    * nevus spilus
    * atypical melanocytic proliferation
    * lentigo simplex
    * lentigo NOS
    with any other 

  * If the *image* `meta.clinical.melanocytic` is one of: