# Metadata
The following metadata fields are currently recognized, and will be parsed and validated. Any additional metadata fields (not matching one of these names) will be stored without validation as inaccessible "unstructured" metadata.

## Acquisition Metadata

* `image_type`
  * Allowed values:
    * `dermoscopic`
    * `clinical: close-up`
    * `clinical: overview` 
    * `TBP tile: close-up`
    * `TBP tile: overview`
  * Stored as: `meta.acquisition.image_type`

### Clinical Metadata: Dermoscopy

The following metadata fields only apply when `meta.acquisition.image_type` is `dermoscopic`:

* `dermoscopic_type`
  * Allowed values:
    * `contact polarized`
    * `contact non-polarized`
    * `non-contact polarized`
  * Stored as: `meta.acquisition.dermoscopic_type`

### Clinical Metadata: TBP

The following metadata fields only apply when `meta.acquisition.image_type` is `TBP tile: close-up` or `TBP tile: overview`:

* `tbp_tile_type`
  * Allowed values:
    * `3D: white`
    * `3D: XP`
    * `2D`
  * Stored as: `meta.acquisition.tbp_tile_type`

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
  * Stored as: `meta.clinical.anatom_site_general`

* `age`
  * Allowed values:
    * any integer
    * `85` (aliases: `85+`)
  * Stored as: `meta.clinical.age_approx`
  * Note: this value will be automatically clipped at `85`, where any value greater than this will be stored as `85`.
  * Note: this value will automatically rounded to 5-year intervals, to ensure data de-identification. However, the original value will continue to be stored internally as private metadata.

* `sex`
  * Allowed values:
    * `male`
    * `female`
  * Stored as: `meta.clinical.sex`

* `family_hx_mm`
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
  * Note: this value will automatically be converted to units of `mm`, once stored.

* `diagnosis`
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

* `melanocytic`
  * Allowed values:
    * `true` (aliases: `yes`)
    * `false` (aliases: `no`)
  * Stored as: `meta.clinical.melanocytic`

* `benign_malignant`
  * Allowed values:
    * `benign`
    * `malignant`
    * `indeterminate`
    * `indeterminate/benign`
    * `indeterminate/malignant`
  * Stored as: `meta.clinical.benign_malignant`
  * Note: the value of `benign_malignant` interacts with `meta.clinical.diagnosis`:
    * If `meta.clinical.diagnosis` is `melanoma`, then `benign_malignant` must be `malignant`.
    * If `meta.clinical.diagnosis` is `nevus`, then `benign_malignant` must be `benign`, `indeterminate/benign`, or `indeterminate`.

* `diagnosis_confirm_type`
  * Allowed values:
    * `histopathology`
    * `serial imaging showing no change`
    * `single image expert consensus`
    * `confocal microscopy with consensus dermoscopy`
    * `single contributor clinical assessment`
  * Stored as: `meta.clinical.diagnosis_confirm_type`
  * Note: the value of `diagnosis_confirm_type` interacts with `meta.clinical.benign_malignant`:
    * If `meta.clinical.benign_malignant` is `indeterminate/benign`, `indeterminate/malignant`, `indeterminate`, or `malignant` (i.e. anything other than `benign` or absent), then `diagnosis_confirm_type` must be `histopathology`.

* `patient_id`
  * Allowed values:
    * any string
  * Stored as: `meta.clinical.patient_id`
  * Note: the value stored will be mapped to a well structured patient id of the format: `IP_1234567`. The original value will never be publicly accessible. 
  * Note: the interaction with the `lesion_id` field.

* `lesion_id`
  * Allowed values:
    * any string
  * Stored as: `meta.clinical.lesion_id`
  * Note: the value stored will be mapped to a well structured lesion id of the format: `IL_1234567`. The original value will never be publicly accessible. 
  * Note: the same `lesion_id` value can't belong to multiple instances of the same `patient_id`.

* `acquisition_day`
  * Allowed values:
    * any integer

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
  * Stored as: `meta.clinical.nevus_type`

### Clinical Metadata: Melanoma

The following metadata fields only apply when `meta.clinical.diagnosis` is `melanoma`:

* `mel_thick_mm`
  * Allowed values:
    * floating-point value with units of `mm`
      * e.g. `4.5 mm`, `1mm`, or `3.25`
  * Stored as: `meta.clinical.mel_thick_mm`

* `mel_class`
  * Allowed values:
    * `melanoma in situ`
    * `invasive melanoma`
    * `recurrent/persistent melanoma, in situ`
    * `recurrent/persistent melanoma, invasive`
    * `melanoma NOS`
  * Stored as: `meta.clinical.mel_class`

* `mel_type`
  * Allowed values:
    * `superficial spreading melanoma`
    * `nodular melanoma`
    * `lentigo maligna melanoma`
    * `acral lentiginous melanoma`
    * `melanoma NOS`
  * Stored as: `meta.clinical.mel_type`

* `mel_mitotic_index`
  * Allowed values:
    * `0/mm^2` 
    * `<1/mm^2`
    * `1/mm^2`
    * `2/mm^2`
    * `3/mm^2`
    * `4/mm^2`
    * `>4/mm^2`
  * Stored as: `meta.clinical.mel_mitotic_index`

* `mel_ulcer`
  * Allowed values:
    * `true` (aliases: `yes`)
    * `false` (aliases: `no`)
  * Stored as: `meta.clinical.mel_ulcer`