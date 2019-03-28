# Metadata
Metadata may be added to an **image** by users with `EDIT` access to the containing **dataset**.

The following metadata fields are currently recognized, and will be parsed and validated. Any additional metadata fields (not matching one of these names) will be stored without validation as publicly-accessible "unstructured" metadata under `meta.unstructured`.

## Acquisition Metadata

* `image_type`
  * Allowed values:
    * `dermoscopic`
    * `clinical`
    * `overview`
    * `unknown` (aliases: `''`)
  * Stored as: `meta.acquisition.image_type`

### Clinical Metadata: Dermoscopy

The following metadata fields only apply when `meta.acquisition.image_type` is `dermoscopic`:

* `dermoscopic_type` (aliases: `dermoscopy_type`)
  * Allowed values:
    * `contact polarized`
    * `contact non-polarized`
    * `non-contact polarized`
    * `unknown` (aliases: `''`, `not applicable`)
  * Stored as: `meta.acquisition.dermoscopic_type`

## Clinical Metadata
* `anatom_site_general`
  * Allowed values:
    * `head/neck`
    * `upper extremity`
    * `lower extremity`
    * `anterior torso`
    * `posterior torso`
    * `palms/soles`
    * `lateral torso`
    * `oral/genital`
    * `unknown` (aliases: `''`)
  * Stored as: `meta.clinical.anatom_site_general`

* `age`
  * Allowed values:
    * any integer
    * `85` (aliases: `85+`)
    * `unknown` (aliases: `''`)
  * Stored as: `meta.clinical.age_approx`
  * Note: this value will be automatically clipped at `85`, where any value greater than this will be stored as `85`.
  * Note: this value will automatically rounded to 5-year intervals, to ensure data de-identification. However, the original value will continue to be stored internally as private metadata.

* `sex` (aliases: `gender`)
  * Allowed values:
    * `male` (aliases: `m`)
    * `female` (aliases: `f`)
    * `unknown` (aliases: `''`)
  * Stored as: `meta.clinical.sex`

* `family_hx_mm` (aliases: `FamHxMM`)
  * Allowed values:
    * `true` (aliases: `yes`)
    * `false` (aliases: `no`)
    * `unknown` (aliases: `''`)
  * Stored as: `meta.clinical.family_hx_mm`

* `personal_hx_mm`
  * Allowed values:
    * `true` (aliases: `yes`)
    * `false` (aliases: `no`)
    * `unknown` (aliases: `''`)
  * Stored as: `meta.clinical.personal_hx_mm`

* `clin_size_long_diam_mm`
  * Allowed values:
    * floating-point value with units of `um`, `mm`, or `cm`
      * e.g. `4.5 mm`, or `1cm`
    * `unknown` (aliases: `''`)
  * Stored as: `meta.clinical.clin_size_long_diam_mm`
  * Note: this value will automatically be converted to units of `mm`, once stored.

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
    * `unknown` (aliases: `''`)
  * Stored as: `meta.clinical.diagnosis`

* `melanocytic`
  * Allowed values:
    * `true` (aliases: `yes`)
    * `false` (aliases: `no`)
    * `unknown` (aliases: `''`)
  * Stored as: `meta.clinical.melanocytic`
  * Note: the value of `melanocytic` interacts with `meta.clinical.diagnosis`:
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

* `benign_malignant` (aliases: `ben_mal`)
  * Allowed values:
    * `benign`
    * `malignant`
    * `indeterminate` (aliases: `indeterminable`)
    * `indeterminate/benign`
    * `indeterminate/malignant`
    * `unknown` (aliases: `''`)
  * Stored as: `meta.clinical.benign_malignant`
  * Note: the value of `benign_malignant` interacts with `meta.clinical.diagnosis`:
    * If `meta.clinical.diagnosis` is `melanoma`, then `benign_malignant` must be `malignant` (and if absent, will be automatically set as such).
    * If `meta.clinical.diagnosis` is `nevus`, then `benign_malignant` must be `benign`, `indeterminate/benign`, or `indeterminate` (and if absent and `diagnosis_confirm_type` is not `histopathology` or absent, will automatically be set as such).
    * If `meta.clinical.diagnosis` is `basal cell carcinoma` or `squamous cell carcinoma`, and if `benign_malignant` is `benign` or `indeterminate/benign`, then a warning will be issued.

* `diagnosis_confirm_type`
  * Allowed values:
    * `histopathology`
    * `serial imaging showing no change`
    * `single image expert consensus`
    * `confocal microscopy with consensus dermoscopy`
    * `unknown` (aliases: `''`)
  * Stored as: `meta.clinical.diagnosis_confirm_type`
  * Note: the value of `diagnosis_confirm_type` interacts with `meta.clinical.benign_malignant`:
    * If `meta.clinical.benign_malignant` is `indeterminate/benign`, `indeterminate/malignant`, `indeterminate`, or `malignant` (i.e. anything other than `benign` or absent), then `diagnosis_confirm_type` must be `histopathology` (and if absent, will be automatically set as such).

### Clinical Metadata: Nevus

The following metadata fields only apply when `meta.clinical.diagnosis` is `nevus` or `nevus spilus`:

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
    * `unknown` (aliases: `''`, `not applicable`)
  * Stored as: `meta.clinical.nevus_type`

### Clinical Metadata: Melanoma

The following metadata fields only apply when `meta.clinical.diagnosis` is `melanoma`:

* `mel_thick_mm` (aliases: `mel_thick`)
  * Allowed values:
    * floating-point value with units of `mm`
      * e.g. `4.5 mm`, `1mm`, or `3.25`
    * `unknown` (aliases: `''`, 'not applicable')
  * Stored as: `meta.clinical.mel_thick_mm`

* `mel_class`
  * Allowed values:
    * `melanoma in situ`
    * `invasive melanoma`
    * `recurrent/persistent melanoma, in situ` (aliases: `recurrent/persistent melanoma in situ`)
    * `recurrent/persistent melanoma, invasive` (aliases: `recurrent/persistent melanoma invasive`)
    * `melanoma NOS` (aliases: `melanoma nos`)
    * `unknown` (aliases: `''`, `not applicable`)
  * Stored as: `meta.clinical.mel_class`

* `mel_type`
  * Allowed values:
    * `superficial spreading melanoma` (aliases: `ssm`)
    * `nodular melanoma`
    * `lentigo maligna melanoma` (aliases: `lmm`)
    * `acral lentiginous melanoma` (aliases: `alm`)
    * `melanoma NOS` (aliases: `melanoma nos`)
    * `unknown` (aliases: `''`, `not applicable`)
  * Stored as: `meta.clinical.mel_type`

* `mel_mitotic_index` (aliases: `mel_mit`)
  * Allowed values:
    * `0/mm^2` (aliases: `0/mm2`)
    * `<1/mm^2` (aliases: `<1/mm2`)
    * `1/mm^2` (aliases: `1/mm2`)
    * `2/mm^2` (aliases: `2/mm2`)
    * `3/mm^2` (aliases: `3/mm2`)
    * `4/mm^2` (aliases: `4/mm2`)
    * `>4/mm^2` (aliases: `>4/mm2`)
    * `unknown` (aliases: `''`, `not applicable`)
  * Stored as: `meta.clinical.mel_mitotic_index`

* `mel_ulcer` (aliases: `ulcer`)
  * Allowed values:
    * `true` (aliases: `yes`)
    * `false` (aliases: `no`)
    * `unknown` (aliases: `''`, `not applicable`)
  * Stored as: `meta.clinical.mel_ulcer`