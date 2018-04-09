# Metadata
Metadata may be added to an **image** by users with `EDIT` access to containing **dataset**.

The following metadata fields are currently recognized, and will be parsed and validated:

* Note: Any metadata values of `unknown` or `''` (empty string) are always allowed. These will be validated as though the field was absent.*

* `image_type`
  * Allowed values:
    * `dermoscopic`
    * `clinical`
    * `overview`
  * Stored as: `meta.acquisition.image_type`

* `dermoscopic_type` (aliases: `dermoscopy_type`)
  * Allowed values:
    * `contact polarized`
    * `contact non-polarized`
    * `non-contact polarized`
    * 'not applicable'
  * Stored as: `meta.acquisition.dermoscopic_type`

* `age`
  * Allowed values:
    * any integer
  * Stored as: `meta.clinical.age_approx`
  * Note: this value will automatically rounded to 5-year intervals, to ensure data de-identification. However, the original value will continue to be stored internally as private metadata.

* `sex` (aliases: `gender`)
  * Allowed values:
    * `male` (aliases: `m`)
    * `female` (aliases: `f`)
  * Stored as: `meta.clinical.sex`

* `family_hx_mm` (aliases: `FamHxMM`)
  * Allowed values:
    * `true` (aliases: `yes`)
    * `false` (aliases: `no`)
  * Stored as: `meta.clinical.family_hx_mm`

* `personal_hx_mm`
  * Allowed values:
    * `true` (aliases: `yes`)
    * `false` (aliases: `no`)
  * Stored as: `meta.clinical.personal_hx_mm`

* `clin_size_long_diam_mm`
  * Allowed values:
    * floating-point value with units of `um`, `mm`, or `cm`
      * e.g. `4.5 mm`, or `1cm`
  * Stored as: `meta.clinical.clin_size_long_diam_mm`

* `melanocytic`
  * Allowed values:
    * `true` (aliases: `yes`)
    * `false` (aliases: `no`)
  * Stored as: `meta.clinical.melanocytic`
  * Note, the value of `melanocytic` interacts with `meta.clinical.diagnosis`:
    * An **image** has a *melancytic diagnosis* if `meta.clinical.diagnosis` is known and is one of:
      * `AIMP`
      * `melanoma`
      * `melanoma metastasis`
      * `nevus`
      * `nevus spilus`
      * `atypical melanocytic proliferation`
      * `lentigo simplex`
      * `lentigo NOS`

    and an image has a *non-melancytic diagnosis* if `meta.clinical.diagnosis` is known and has another value.
    * If an **image** has a *melancytic diagnosis*, then `melanocytic` will unconditionally be set to `true`. If a `false` value is provided, a warning will be issued.
    * If an **image** has a *non-melancytic diagnosis*, then `melanocytic` will unconditionally be set to `false`. If a `true` value is provided, a warning will be issued.
    * If an **image** has an unknown `meta.clinical.diagnosis`, then the provided value of `melanocytic` will be respected and used.
    * Accordingly, a value of `melanocytic` should always be provided if known, as it will either provide useful data in the absence of `meta.clinical.diagnosis` or serve as a helpful guard against data errors otherwise.

* `diagnosis_confirm_type`
  * Allowed values:
    * `histopathology`
    * `serial imaging showing no change`
    * `single image expert consensus`
    * `confocal microscopy with consensus dermoscopy`
  * Stored as: `meta.clinical.diagnosis_confirm_type`
  * TODO: validation logic

* `benign_malignant` (aliases: `ben_mal`)
  * Allowed values:
    * `benign`
    * `malignant`
    * `indeterminate` (aliases: `indeterminable`)
    * `indeterminate/benign`
    * `indeterminate/malignant`
  * Stored as: `meta.clinical.benign_malignant`
  * TODO: validation logic

* `diagnosis` (aliases: `path_diagnosis`)
  * Allowed values:
    * `actinic keratosis`
    * `adnexal tumor`
    * `AIMP`
    * `angiokeratoma`
    * `angioma`
    * `basal cell carcinoma`
    * `cafe-au-lait macule`
    * `dermatofibroma`
    * `ephelis`
    * `lentigo NOS`
    * `lentigo simplex`
    * `lichenoid keratosis`
    * `melanoma`
    * `melanoma metastasis`
    * `merkel cell carcinoma`
    * `mucosal melanosis`
    * `nevus`
    * `nevus spilus`
    * `seborrheic keratosis`
    * `solar lentigo`
    * `squamous cell carcinoma`
    * `clear cell acanthoma`
    * `atypical spitz tumor`
    * `acrochordon`
    * `angiofibroma or fibrous papule`
    * `neurofibroma`
    * `pyogenic granuloma`
    * `scar`
    * `sebaceous adenoma`
    * `sebaceous hyperplasia`
    * `verruca`
    * `atypical melanocytic proliferation`
    * `epidermal nevus`
    * `pigmented benign keratosis`
    * `vascular lesion`
    * `other`
  * Stored as: `meta.clinical.diagnosis`
  * TODO: validation logic

* `nevus_type`
  * Allowed values:
    * `blue`
    * `combined`
    * `nevus NOS`
    * `deep penetrating`
    * `halo`
    * `persistent/recurrent`
    * `pigmented spindle cell of reed`
    * `plexiform spindle cell`
    * `special site`
    * `spitz`
  * Stored as: `meta.clinical.nevus_type`
  * TODO: validation logic