Annotation format for Phase 2

### General Overview 

An annotation for a given image/object is currently stored as a nested JSON object; we will likely be wrapping this in the near future within a _meta_ object where all available annotations for _every_ annotation and annotator that has been applied to an object is visible within a single resource.


### How Annotations and Markups are Stored:
In Phase 2, we are using a superpixel/tile-based approach to image markup.  The actual coordinates/region that is marked up is stored as a separate PNG file that is a label map; so selecting all the voxels corresponding to index = 2 would extract a small region of the screen.  Please note that we are using two channels  ( R and alpha channel I believe) for the label map so we can support > 256 indexes.  

For example,  the top level tag/annotation has the first elelement as **p2** for phase2; phase2 then has a number of properties, the first of which is **image**; image then has relevant metadata including file size, folderID (which is where things are stored in the GIRDER framework), baseParentID, and other top level tags. _Importantly_ within this **image** object, is a second dictionary called **meta**, which as you may guess includes additional metadata.  Particularly relevant in this **meta** field are the amount of time it took to complete the various subphases (p1A,B and C) as well as the user who did this. 

###Phase 2 Annotation/Markups 

The next top-level tag that is relevant is **user_annotation**, which can seem overwhelming at first glance.  For actual __markup__ of images, in most cases we are NOT having the annotator actually do hand drawing of regions.  We generate a super-pixel map which is stored as a separate PNG file (ADD Link to example image/and description) which is a label map.  The image normally appears to show blobs of ever-increasing intensity which corresponds to the index/label of that specific image region.  So in the case where a user marked up c_dbrown, this would refer to "Color Dark Brown" that the user annotated.  This annotation is then followed by a list of integers; the # of integers in this list exactly corresponds to the number of super pixels that were generated for that specific image.  The number and size of the super pixels is a tunable parameter this is set by one of the image annotators/curators during phase 1A/B/C.   
## Sample JSON

    {
    "p2": {
        "image": {
            "size": 2798371,
            "lowerName": "uda0000046219997d1001.tif",
            "updated": "2015-01-30 23:42:31.712000",
            "folderId": "5460257cbae47821f880258b",
            "description": "",
            "created": "2014-10-09 19:37:20.596000",
            "baseParentType": "collection",
            "meta": {
                "p1a_user": "5450e996bae47865794e4d0d",
                "p1b_result": "ok",
                "p1a_stop_time": 1414599701958,
                "site": "msk",
                "p1c_result": "ok",
                "p1c_folder_id": "5460049bbae47821f8802587",
                "p1b_user": "54cb967ebae47819d8e4c724",
                "ben_mal": "benign",
                "convertedFilename": "uda0000046219997d1001.tif",
                "p1c_user": "54cb967ebae47819d8e4c724",
                "id1": "462",
                "p1a_start_time": 1414599621729,
                "qc_result": "ok",
                "originalFilename": "uda0000046219997d1001.jpg",
                "convertedMimeType": "image/tiff",
                "p1b_folder_id": "54411dd3bae478661558fac9",
                "qc_user": "5436c6e7bae4780a676c8f93",
                "p1b_stop_time": 1422661250935,
                "p1a_folder_id": "5436e449bae478396759f52e",
                "p1c_start_time": 1422661330476,
                "originalMimeType": "image/jpeg",
                "study": "uda",
                "qc_folder_id": "5436e3abbae478396759f0ce",
                "isic_id": "uda0000046219997d1001",
                "p1c_stop_time": 1422661333949,
                "p1b_start_time": 1422661238860,
                "diagnosis": "CMN",
                "p1a_result": "ok"
            },
            "baseParentId": "5428cb05bae478621f6159ea",
            "creatorId": "5436c6e7bae4780a676c8f93",
            "_id": "5436e3f0bae478396759f466",
            "name": "uda0000046219997d1001.tif"
        },
        "user_annotation": {
            "c_dbrown": [
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                2,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0
            ],
            "str_regbrglob": [
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                2,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                2,
                0,
                2,
                0,
                2,
                2,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                2,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0
            ],
            "pattern": {
                "id": "globular",
                "name": "Pattern- Globular"
            },
            "c_lbrown": [
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                2,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                2,
                2,
                0,
                2,
                2,
                2,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0
            ],
            "patternsym": {
                "id": "symp_twoaxes",
                "name": "Pattern Symmetry- two axes"
            },
            "shapesym": {
                "id": "sym_twoaxes",
                "name": "Symmetry- two axes"
            },
            "organization": {
                "id": "org_un",
                "name": "Organized- Unsure"
            }
        },
        "user": {
            "groupInvites": [],
            "firstName": "Ashfaq",
            "created": "2015-01-30 20:22:31.550000",
            "admin": false,
            "lastName": "Marghoob",
            "_accessLevel": 2,
            "public": true,
            "groups": [
                "5428cb05bae478621f6159e1",
                "5428cb05bae478621f6159e0"
            ],
            "login": "marghooa",
            "_id": "54cbe807bae47819d8e4c79a",
            "email": "marghooa@mskcc.org",
            "size": 0
        },
        "markup_model": {
            "filemadeby": "rs",
            "tiles": [
                {
                    "header": "Network",
                    "questions": [
                        {
                            "type": "check",
                            "id": "net_typ",
                            "name": "Network- Typical"
                        },
                        {
                            "type": "check",
                            "id": "net_atyp",
                            "name": "Network- Atypical"
                        },
                        {
                            "type": "check",
                            "id": "net_pseudo",
                            "name": "Network- Pseudonetwork"
                        },
                        {
                            "type": "check",
                            "id": "net_neg",
                            "name": "Network- Negative"
                        },
                        {
                            "type": "check",
                            "id": "net_targ",
                            "name": "Network- Target"
                        }
                    ]
                },
                {
                    "header": "Structures",
                    "questions": [
                        {
                            "type": "check",
                            "id": "str_strless",
                            "name": "Structures- Structureless"
                        },
                        {
                            "type": "check",
                            "id": "str_hypo_areas",
                            "name": "Structures- Hypo-pigented areas"
                        },
                        {
                            "type": "check",
                            "id": "str_reg_blotch",
                            "name": "Structures- Regular blotch"
                        },
                        {
                            "type": "check",
                            "id": "str_irreg_blotch",
                            "name": "Structures- Irregular blotch"
                        },
                        {
                            "type": "check",
                            "id": "str_bluewhite",
                            "name": "Structures- Blue/white veil"
                        },
                        {
                            "type": "check",
                            "id": "str_bluegraygran",
                            "name": "Structures- Blue/gray granules"
                        },
                        {
                            "type": "check",
                            "id": "str_scar",
                            "name": "Structures- Scar"
                        },
                        {
                            "type": "check",
                            "id": "str_peribrown",
                            "name": "Structures- peripheral brown structureless areas"
                        },
                        {
                            "type": "check",
                            "id": "str_bluegraydots",
                            "name": "Structures- Blue/Gray dots"
                        },
                        {
                            "type": "check",
                            "id": "str_streaks",
                            "name": "Structures- Streaks"
                        },
                        {
                            "type": "check",
                            "id": "str_pseudo",
                            "name": "Structures- Pseudopods"
                        },
                        {
                            "type": "check",
                            "id": "str_radialstream",
                            "name": "Structures- Radial streaming"
                        },
                        {
                            "type": "check",
                            "id": "str_irrstreaks",
                            "name": "Structures - Irregular streaks"
                        },
                        {
                            "type": "check",
                            "id": "str_lines",
                            "name": "Structures- Lines"
                        },
                        {
                            "type": "check",
                            "id": "str_circle",
                            "name": "Structures- Circles"
                        },
                        {
                            "type": "check",
                            "id": "str_clod",
                            "name": "Structures- Clods"
                        },
                        {
                            "type": "check",
                            "id": "str_chrys",
                            "name": "Structures- Chrysalis"
                        },
                        {
                            "type": "check",
                            "id": "str_rhomb",
                            "name": "Structures- Rhomboid"
                        },
                        {
                            "type": "check",
                            "id": "str_regress",
                            "name": "Structures- Regresssion"
                        }
                    ]
                },
                {
                    "header": "Dots and globs",
                    "questions": [
                        {
                            "type": "check",
                            "id": "str_regblackdots",
                            "name": "Structures- Regular black dots"
                        },
                        {
                            "type": "check",
                            "id": "str_regbrdots",
                            "name": "Structures- Regular brown dots"
                        },
                        {
                            "type": "check",
                            "id": "str_irrblackdots",
                            "name": "Structures- Irregular black dots"
                        },
                        {
                            "type": "check",
                            "id": "str_periblack",
                            "name": "Structures- Peripheral black dots/globules"
                        },
                        {
                            "type": "check",
                            "id": "str_irrbrdots",
                            "name": "Structures- Irregular brown dots"
                        },
                        {
                            "type": "check",
                            "id": "str_irrbluedots",
                            "name": "Structures- Irregular blue dots"
                        },
                        {
                            "type": "check",
                            "id": "str_irrred",
                            "name": "Structures- Irregular red"
                        },
                        {
                            "type": "check",
                            "id": "str_regblackglob",
                            "name": "Structures- Regular black globules"
                        },
                        {
                            "type": "check",
                            "id": "str_regbrglob",
                            "name": "Structures- Regular brown globules"
                        },
                        {
                            "type": "check",
                            "id": "str_regblueglob",
                            "name": "Structures- Regular blue globules"
                        },
                        {
                            "type": "check",
                            "id": "str_irrblackglob",
                            "name": "Structures- Irregular black globules"
                        },
                        {
                            "type": "check",
                            "id": "str_irrbrglob",
                            "name": "Structures- Irregular brown globules"
                        },
                        {
                            "type": "check",
                            "id": "str_irrblueglob",
                            "name": "Structures- Irregular blue globules"
                        },
                        {
                            "type": "check",
                            "id": "str_irrbluered",
                            "name": "Structures- Irregular blue/red"
                        }
                    ]
                },
                {
                    "header": "Vessels",
                    "questions": [
                        {
                            "type": "check",
                            "id": "ves_comma",
                            "name": "Vessels- Comma"
                        },
                        {
                            "type": "check",
                            "id": "ves_atyp",
                            "name": "Vessels- Atypical"
                        },
                        {
                            "type": "check",
                            "id": "ves_pinkveil",
                            "name": "Vessels- Pink veil (vascular blush or milky red area)"
                        },
                        {
                            "type": "check",
                            "id": "ves_polymorph",
                            "name": "Vessels- Polymorphous"
                        },
                        {
                            "type": "check",
                            "id": "ves_dotted",
                            "name": "Vessels- Dotted"
                        },
                        {
                            "type": "check",
                            "id": "ves_linearbranch",
                            "name": "Vessels- Linear-branched (arborizing)"
                        },
                        {
                            "type": "check",
                            "id": "ves_serp",
                            "name": "Vessels- Serpentine"
                        },
                        {
                            "type": "check",
                            "id": "ves_hel",
                            "name": "Vessels- Helical/Corkscrew"
                        },
                        {
                            "type": "check",
                            "id": "ves_hairpin",
                            "name": "Vessels- Hairpin/Looped"
                        },
                        {
                            "type": "check",
                            "id": "ves_coil",
                            "name": "Vessels- Coiled/Glomelular"
                        },
                        {
                            "type": "check",
                            "id": "ves_milky",
                            "name": "Vessels- Milky Red Globules"
                        },
                        {
                            "type": "check",
                            "id": "ves_clods",
                            "name": "Vessels- Clods"
                        },
                        {
                            "type": "check",
                            "id": "ves_linear",
                            "name": "Vessels-Linear/Straight"
                        }
                    ]
                },
                {
                    "header": "Other",
                    "questions": [
                        {
                            "type": "check",
                            "id": "oth_lacuna",
                            "name": "Other- Lacuna"
                        },
                        {
                            "type": "check",
                            "id": "oth_milia",
                            "name": "Other- Milia cycts"
                        },
                        {
                            "type": "check",
                            "id": "oth_comedo",
                            "name": "Other- Comedo-like openings"
                        },
                        {
                            "type": "check",
                            "id": "oth_cereb",
                            "name": "Other- Cerebriform"
                        },
                        {
                            "type": "check",
                            "id": "oth_sharpdemarc",
                            "name": "Other- Sharp demarcaedborder"
                        },
                        {
                            "type": "check",
                            "id": "oth_spoke",
                            "name": "Other- Spoke wheel"
                        },
                        {
                            "type": "check",
                            "id": "oth_moth",
                            "name": "Other- Moth eaten border"
                        },
                        {
                            "type": "check",
                            "id": "oth_finger",
                            "name": "Other- fingerprint "
                        },
                        {
                            "type": "check",
                            "id": "oth_leaf",
                            "name": "Other- Maple leaf"
                        },
                        {
                            "type": "check",
                            "id": "oth_ovoids",
                            "name": "Other- Ovoids"
                        },
                        {
                            "type": "check",
                            "id": "oth_blgrayglob",
                            "name": "Other- Blue/gray globules"
                        },
                        {
                            "type": "check",
                            "id": "oth_ulcer",
                            "name": "Other- Ulcer"
                        }
                    ]
                }
            ],
            "lesionlevel": [
                {
                    "header": "Pattern",
                    "questions": [
                        {
                            "shortname": "pattern",
                            "type": "select",
                            "name": "Pattern",
                            "options": [
                                {
                                    "id": "diff_reticular",
                                    "name": "Pattern- Diffuse reticular"
                                },
                                {
                                    "id": "patchy_reticular",
                                    "name": "Pattern- Patchy reticular"
                                },
                                {
                                    "id": "periretic_centhypo",
                                    "name": "Pattern- Peripheral reticular central hypopigmented"
                                },
                                {
                                    "id": "periretic_centhyper",
                                    "name": "Pattern- Peripheral reticular central hyperpigmented"
                                },
                                {
                                    "id": "periretic_centglob",
                                    "name": "Pattern- Peripheral reticular central globular"
                                },
                                {
                                    "id": "homogen",
                                    "name": "Pattern- Homogeneous"
                                },
                                {
                                    "id": "peri_globules",
                                    "name": "Pattern- Peripheral globular"
                                },
                                {
                                    "id": "globular",
                                    "name": "Pattern- Globular"
                                },
                                {
                                    "id": "multi_comp",
                                    "name": "Pattern- Multi-component symmetric"
                                },
                                {
                                    "id": "two_comp_sym",
                                    "name": "Pattern- Two component symmetric"
                                },
                                {
                                    "id": "other",
                                    "name": "Pattern- Other"
                                },
                                {
                                    "id": "pattern_unable",
                                    "name": "Pattern- Unable to determine"
                                }
                            ]
                        },
                        {
                            "type": "textarea",
                            "id": "other_txt",
                            "name": "Pattern comments"
                        }
                    ]
                },
                {
                    "header": "Organization",
                    "questions": [
                        {
                            "shortname": "organization",
                            "type": "select",
                            "name": "Organization",
                            "options": [
                                {
                                    "id": "org_yes",
                                    "name": "Organized- Yes"
                                },
                                {
                                    "id": "org_no",
                                    "name": "Organized- No"
                                },
                                {
                                    "id": "org_un",
                                    "name": "Organized- Unsure"
                                }
                            ]
                        },
                        {
                            "shortname": "shapesym",
                            "type": "select",
                            "name": "Shape Symmetry",
                            "options": [
                                {
                                    "id": "sym_twoaxes",
                                    "name": "Symmetry- two axes"
                                },
                                {
                                    "id": "sym_oneaxis",
                                    "name": "Symmetry- one axis"
                                },
                                {
                                    "id": "sym_none",
                                    "name": "Symmetry- no axes"
                                },
                                {
                                    "id": "sym_un",
                                    "name": "Symmetry- Unsure"
                                }
                            ]
                        },
                        {
                            "shortname": "patternsym",
                            "type": "select",
                            "name": "Pattern Symmetry",
                            "options": [
                                {
                                    "id": "symp_twoaxes",
                                    "name": "Pattern Symmetry- two axes"
                                },
                                {
                                    "id": "symp_oneaxis",
                                    "name": "Pattern Symmetry- one axis"
                                },
                                {
                                    "id": "symp_none",
                                    "name": "Pattern Symmetry- no axes"
                                },
                                {
                                    "id": "symp_un",
                                    "name": "Pattern Symmetry- Unsure"
                                }
                            ]
                        },
                        {
                            "shortname": "arch",
                            "type": "select",
                            "name": "Architectural Disorder",
                            "options": [
                                {
                                    "id": "arch_mild",
                                    "name": "Architectural disorder- mild"
                                },
                                {
                                    "id": "arch_mod",
                                    "name": "Architectural disorder- moderate"
                                },
                                {
                                    "id": "arch_marked",
                                    "name": "Architectural disorder- marked"
                                }
                            ]
                        }
                    ]
                },
                {
                    "header": "Border",
                    "questions": [
                        {
                            "shortname": "border",
                            "type": "select",
                            "name": "Border Sharpness",
                            "options": [
                                {
                                    "id": "bord_none",
                                    "name": "Border- none"
                                },
                                {
                                    "id": "bord_one",
                                    "name": "Border- one"
                                },
                                {
                                    "id": "bord_two",
                                    "name": "Border- two"
                                },
                                {
                                    "id": "bord_three",
                                    "name": "Border- three"
                                },
                                {
                                    "id": "bord_four",
                                    "name": "Border- four"
                                },
                                {
                                    "id": "bord_five",
                                    "name": "Border- five"
                                },
                                {
                                    "id": "bord_six",
                                    "name": "Border- six"
                                },
                                {
                                    "id": "bord_seven",
                                    "name": "Border- seven"
                                },
                                {
                                    "id": "bord_eight",
                                    "name": "Border- eight"
                                },
                                {
                                    "id": "bord_unable",
                                    "name": "Border- unable to tell"
                                }
                            ]
                        }
                    ]
                },
                {
                    "header": "Color",
                    "questions": [
                        {
                            "type": "check",
                            "id": "c_lbrown",
                            "name": "Color- Light brown"
                        },
                        {
                            "type": "check",
                            "id": "c_dbrown",
                            "name": "Color- Dark brown"
                        },
                        {
                            "type": "check",
                            "id": "c_white",
                            "name": "Color- White"
                        },
                        {
                            "type": "check",
                            "id": "c_gray",
                            "name": "Color- Gray"
                        },
                        {
                            "type": "check",
                            "id": "c_blue",
                            "name": "Color- Blue"
                        },
                        {
                            "type": "check",
                            "id": "c_black",
                            "name": "Color- Black"
                        },
                        {
                            "type": "check",
                            "id": "c_red",
                            "name": "Color- Red"
                        },
                        {
                            "type": "check",
                            "id": "c_bluegray",
                            "name": "Color- Blue/gray"
                        },
                        {
                            "type": "check",
                            "id": "c_bluewhite",
                            "name": "Color- Blue/white"
                        }
                    ]
                }
            ],
            "author": "sd"
        },
        "result": {
            "p2_folder_id": "5460257cbae47821f880258b",
            "p2_result": "ok",
            "p2_start_time": 1422753662069,
            "p2_stop_time": 1422753747314,
            "p2_user": "54cbe807bae47819d8e4c79a"
        }
    }
}

