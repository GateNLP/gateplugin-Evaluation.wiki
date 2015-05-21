TBD

## Init Time Parameters ##

No init time parameters.

## Run Time Parameters ##

* `annotationType` (List of String, required, no default): The annotation types of the annotations to be evaluated. Only annotations of these types from the key, response and reference annotation are used for the evaluation. At least one annotation type must be specified, if more than one is given, then the evaluation will be done for 
  * each type seperately
  * over all types, micro averaged
  * over all types, macro averaged
* `containingASNameAndType` (String, default: empty/not specified): if this is specified it must be of the form `ASName:Type` (the name of the annotation set, a colon, the annotation type) and these annotations will be used to restrict the key, response, and reference annotations used for the evaluation according to  the setting of `containmentType`. 
* `containmentType` (One of OVERLAPPING, COEXTENSIVE, CONTAINING, default is OVERLAPPING): how the annotations specified in `containingASNameAndType` are used to filter the key, response and reference annotations. For example, if CONTAINING is specified, then any key, response or reference annotation that is contained in the span of of the containing annotation is used, but no others. 
* `evaluationId` (String, default is empty/not specified): The id or name of this evaluation. This id is shown in the output and included in all rows of the TSV files created and it is used as a part of the filename of every tsv file created. See ((TBD)).
* `featureComparison` (One of FEATURE_EQUALITY or FEATURE_SUBSUMPTION): if features are specified, this controls who the feature values between target and response annotations are matched: if FEATURE_EQUALITY is specified, the values of features specified must match, if FEATURE_SUBSUMPTION is specified, only the features which actually occur in the target annotation must match.
* `featureNameNilCluster` (String, default is not specified): [NOT IMPLEMENTED YET] This is the name of a feature that contains the NIL label/cluster id if the annotation is a NIL. 
* `featureNames` (List of String, required, default: the empty list): if this list contains one or more feature names, then a key and response annotation are compared according to the setting of the `featureComparison` parameter. If this list contains a single null value (or the list itself is null) then the response annotation must have all the features in the key annotation and their values must be equal. If this is an empty list, then no features at all are compared: a coextensive annotation will be correct and a overlapping annotation will be partially correct. 
* `keyASName`: (String, default is empty, default annotation set): the annotation set that contains the target/key annotations.
* `listIdsFeatureName`: (String, default: do not use): If this is specified, then the response annotations are assumed to be "List" annotations, indicating a list of possible responses, and the feature is assumed to contain a list if annotation ids of the actual response annotations. The actual response annotations will only get a chance to get compared to a target if the list annotation containing the response annotation id overlaps with a target/key. Therefore, list annotations should cover the range of offsets from the smallest to the largest offset of any of the contained actual annotations. The annotation type name of the list annotation should be the same as the type of the target or response annotation with "List" appended to it.
* `nilTreatment`: (One of NO_NILS, NIL_IS_ABSENT, NIL_CLUSTERS): [NOT IMPLEMENTED YET] How to handle NILs:
  * NO_NILS: no special treatment, all values are treated equally
  * NIL_IS_ABSENT: an annotation having the NIL value is treated as if that annotation would not be here at all. 
  * NIL_CLUSTERS: all annotations with NIL values are handled completely seperately from non-NIL annotations and a score for the best assignment between target and response NIL clusters is calculated
* `nilValue` (String, default is the empty String): a String that indicates a NIL value. If the first or only feature given in the `featureNames` list has that value, the annotation will be treated as a NIL according to the `nilTreatment`. 
* `outputASPrefix` (String, default is not to use an output annotation set): if this is specified, then the set `outputASPrefix-Res` will be created to contain indicator annotations that indicate the locations of correct, incorrect, missing, spurious etc. response annotations. If a reference set is also specified then a set `outputASPrefix-Ref` will be created to contain indicator annotations for the reference set and a set `outputASPrefix-Diff` will be created to contain indiciator annotations for the differences between the reference and response sets.
* `outputDirectoryUrl` (URL, default is not to create any additional output files): if this is specified, then the PR will create or overwrite files in the given directory that contain more detailed measures and couts than the output on standard output. See [[Output Files]] for more information.
* `referenceASName` (String, default is not to use a reference annotation set): if this is specified, then the specified annotation set will be evaluated in addition to the response set and the changes between the two sets will be recorded
* `responseASName` (String, requried, empty means the default annotation set): teh annotation set containing the response annotations.
* `scoreFeatureName` (String, if empty, no evaluation by scores): the name of a feature in the response annotations that contains a score (a value that can be converted to double). If that feature is specified then the evaluation will be done according to the `whichThresholds` parameter, including in each evaluation only those annotations where the score is larger or equal than each of the used thresholds. If a `listIdsFeatureName` is specified, then the `scoreFeatureName` is the feature to be used for sorting the annotations in the annotation list.
`whichThresholds` (One of USE_ALL, USE_ALLROUNDED, USE_11FROM0TO1, USE_21FROM0TO1): specifies which thresholds to use for the evaluation by thresholds:
  * USE_ALL: all scores that occur in any of the response annotations
  * USE_ALLROUNDED: all scores that occur in any of the response annotations, rounded to two places after the decimal point. NOTE: the measures shown for one of these values may be different from what you get for the same value using USE_ALL or USE_11FROM0TO1, because this option not only chooses certain thresholds, but also changes the values of the scores it uses by rounding.
  * USE_11FROM0TO1: use the 11 values 0.0, 0.1, ... 1.0
  * USE_21FROM0TO1: use the 21 values 0.0, 0.05, 0.10, 0.15, ... 1,0
