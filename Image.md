# Metadata
Metadata may be added to an **image** by users with `EDIT` access to containing **dataset**.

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
  * Note, the value of `melanocytic` interacts with `meta.clinical.diagnosis`:
    * An **image** has a *melancytic diagnosis* if `meta.clinical.diagnosis` is known and is one of:
      * AIMP
      * melanoma
      * melanoma metastasis
      * nevus
      * nevus spilus
      * atypical melanocytic proliferation
      * lentigo simplex
      * lentigo NOS

    and an image has a *non-melancytic diagnosis* if `meta.clinical.diagnosis` is known and has another value.
    * If an **image** has a *melancytic diagnosis*, then `melanocytic` will unconditionally be set to `true`. If a `false` value is provided, a warning will be issued.
    * If an **image** has a *non-melancytic diagnosis*, then `melanocytic` will unconditionally be set to `false`. If a `true` value is provided, a warning will be issued.
    * If an **image** has an unknown `meta.clinical.diagnosis`, then the provided value of `melanocytic` will be respected and used.
    * Accordingly, a value of `melanocytic` should always be provided if known, as it will either provide useful data in the absence of `meta.clinical.diagnosis` or serve as a helpful guard against data errors otherwise.