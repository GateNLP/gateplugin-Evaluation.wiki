This PR can be used to calculate tagging measures for the processed documents.
This PR calculates measures similar to what CorpusQA in the GUI does, but there are a number of differences:
* Because it is a PR, it is easy to include one or more evaluations into any existing pipeline or create a separate pipeline which runs any number of evaluations.
* The PR allows to restrict the evaluation to only parts of a document indicated by "containing annotations"
* The PR can evaluate both the actual responses and a reference set (e.g. the responses of an earlier version of an algorithm or the responses of a reference algorithm).
* The PR can create annotations ("indicator annotations") which indicate where a corrrect/incorrect etc. response was found
* If a reference set is used too, the PR can create annotations which indicate how responses changed between the reference and the response set.
* The PR can evaluate annotations where the response type is different from the key type. For example the annotations in the key set could be of type "Mention" and the annotations in the response set could be of type "TmpEntity" if the type is listed in the annotation types parameter as "Mention=TmpEntity". 
* Unlike corpusQA, the measures include the "true number" of missing and spurious annotations, both for strict and lenient comparison. The corpusQA count of "missing" annotations includes both those cases where a key has no response at all and those where an incorrect response is present (and the correct response is this missing). The "true missing"  count represents just those cases where there is no response at all. In addition to true missing and true spurious counts, this PR also creates counts for incorrect (strict and partial) responses. 
* The PR can optionally create a TSV output file with all the data per document and over all documents and the plugin includes R scripts to generate additional statistics from those TSV files (see TBD)

NOTE: some planned features are still missing:
* currently, the PR can only be run single-threaded. 
* currently, there is no support for evaluating "named NILs" or NIL-clusters.

## Init Time Parameters ##

This PR does not have any init time parameters.

## Run Time Parameters ##

NOTE: If a parameter of type String is "expandable" then it can contain variables like `$prop{some.java.property}` or `$env{ENVIRONMENT_VARIABLE}` which will be replaced by the corresponding java property or environment variable, if that exists. See [gate.Utils.replaceVariablesInString](http://jenkins.gate.ac.uk/job/GATE-Nightly/javadoc/gate/Utils.html#replaceVariablesInString(java.lang.String, java.lang.Object...))

* `addDocumentFeatures` (boolean, required, default: true): if this is true, then per-document evaluation measures will be added as document features. The document features will have the format: `evaluateTagging.<refOrResponse>.<evaluation-id>.<annotationSet>.<annotationType>.<measureName>` where `<refOrResponse>` is either `reference` or `response` indicating the evaluation for the reference set or response set, `<evalation-id>` is the value of the `evaluationId` parameter, `<annotationSet>` is the annotation set name of the response or reference set evaluated, `<annotationType>` is the annotation type name or `[All]` for evaluation over all types micro-averaged, and `<measureName>` is the name of the evaluation measure. 
* `annotationTypes` (List of String, required, no default): The annotation types of the annotations to be evaluated. Only annotations of these types from the key, response and reference annotation are used for the evaluation. It is possible to match different types in the key and response/reference sets by specifying the type as `keyType=responseType`. In that case the response set type and reference set types must still be identical, if a reference set is used. At least one annotation type must be specified, if more than one is given, then the evaluation will be done for 
  * each type seperately
  * over all types, micro averaged
  * over all types, macro averaged
* `containingASNameAndType` (String, expandable, default: empty/not specified): if this is specified it must be of the form `ASName:Type` (the name of the annotation set, a colon, the annotation type) and these annotations will be used to restrict the key, response, and reference annotations used for the evaluation according to  the setting of `containmentType`. 
* `containmentType` (One of OVERLAPPING, COEXTENSIVE, CONTAINING, default is OVERLAPPING): how the annotations specified in `containingASNameAndType` are used to filter the key, response and reference annotations. For example, if CONTAINING is specified, then any key, response or reference annotation that is contained in the span of of the containing annotation is used, but no others. 
* `evaluationId` (String, expandable, default is empty/not specified): The id or name of this evaluation. This id is shown in the output and included in all rows of the TSV files created and it is used as the start of the filename of every tsv file created. The final expanded evaluation id must not contain any characters which are not allowed as part as a file name, be especially careful with slashes which will be interpreted as part of the final output file path for the TSV files!
* `featureComparison` (One of FEATURE_EQUALITY or FEATURE_SUBSUMPTION): if features are specified, this controls who the feature values between target and response annotations are matched: if FEATURE_EQUALITY is specified, the values of features specified must match, if FEATURE_SUBSUMPTION is specified, only the features which actually occur in the target annotation must match.
* `featureNames` (List of String, required, default: the empty list): if this list contains one or more feature names, then a key and response annotation are compared according to the setting of the `featureComparison` parameter.  If this is an empty list, then no features at all are compared: a coextensive annotation will be correct and a overlapping annotation will be partially correct. 
* `keyASName`: (String, expandable, default is empty, default annotation set): the annotation set that contains the target/key annotations.
* `nilTreatment`: (One of NO_NILS, NIL_IS_ABSENT, NIL_CLUSTERS): [NOT IMPLEMENTED YET] How to handle NILs:
  * NO_NILS: no special treatment, all values are treated equally
  * NIL_IS_ABSENT: an annotation having the NIL value is treated as if that annotation would not be here at all. 
* `nilValue` (String, default is the empty String): a String that indicates a NIL value. If the first or only feature given in the `featureNames` list has that value, the annotation will be treated as a NIL according to the `nilTreatment`. 
* `outputASPrefix` (String, expandable, default is not to use an output annotation set): if this is specified, then the set `outputASPrefix-Res` will be created to contain indicator annotations that indicate the locations of correct, incorrect, missing, spurious etc. response annotations. If a reference set is also specified then a set `outputASPrefix-Ref` will be created to contain indicator annotations for the reference set and a set `outputASPrefix-Diff` will be created to contain indiciator annotations for the differences between the reference and response sets.
* `outputDirectoryUrl` (URL, default is not to create any additional output files): if this is specified, then the PR will create or overwrite files in the given directory that contain more detailed measures and counts than the output on standard output. See [[Output Files]] for more information.
* `outputDirectoryString` (String, expandable, default is not to create any additional output files): if this is specified, then the PR will create or overwrite files in the given directory that contain more detailed measures and counts than the output on standard output. See [[Output Files]] for more information. This parameter, unlike `outputDirectoryUrl` can contain string variables. Note that if both `outputDirectoryUrl` and `outputDirectoryString` are specified, the URL takes precedence. If neither of the two parameters are specified, no additional output is produced.
* `referenceASName` (String, expandable, default is not to use a reference annotation set): if this is specified, then the specified annotation set will be evaluated in addition to the response set and the changes between the two sets will be recorded
* `responseASName` (String, expandable, required, empty means the default annotation set): teh annotation set containing the response annotations.
* `scoreFeatureName` (String, expandable, if empty, no evaluation by scores): the name of a feature in the response annotations that contains a score (a value that can be converted to double). If that feature is specified then the evaluation will be done according to the `whichThresholds` parameter, including in each evaluation only those annotations where the score is larger or equal than each of the used thresholds. 
`whichThresholds` (One of USE_ALL, USE_ALLROUNDED, USE_11FROM0TO1, USE_21FROM0TO1): specifies which thresholds to use for the evaluation by thresholds:
  * USE_ALL: all scores that occur in any of the response annotations
  * USE_ALLROUNDED: all scores that occur in any of the response annotations, rounded to two places after the decimal point. NOTE: the measures shown for one of these values may be different from what you get for the same value using USE_ALL or USE_11FROM0TO1, because this option not only chooses certain thresholds, but also changes the values of the scores it uses by rounding.
  * USE_11FROM0TO1: use the 11 values 0.0, 0.1, ... 1.0
  * USE_21FROM0TO1: use the 21 values 0.0, 0.05, 0.10, 0.15, ... 1,0
