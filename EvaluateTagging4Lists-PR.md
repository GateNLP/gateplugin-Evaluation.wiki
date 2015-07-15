This PR evaluates candidate lists against key annotations. Candidate lists are lists of annotations which are all possible responses for a target, usually ordered by some score (e.g. a confidence or a quality score). 

This PR expects that candidate lists are represented in a specific way that is compatible with the way how the [AnnotationGraphs](https://github.com/johann-petrak/gateplugin-AnnotationGraphs) plugin represents multiple annotations linked to by a single annotation. 

More specifically, the responses are expected to be "list" annotations: each response or list annotation represents a list of "candidate" annotations by a feature which contains a list of the annotation ids of all candidate annotations. For example if the response type is "LookupList" and the "edgeFeatureName" is "ids" then each "LookupList" annotation must contain a feature "ids" which is of type `List<Integer>` which contains the ids of all candidate annotations. The type of the candidate annotations is not relevant except that it should be different from the type of the "list" annotations. 

Each candidate annotation usually has an additional "score" feature which is expected to contain a Double value that represents the importance of each candidate. The PR will sort each candidate list by the corresponding score value and create measures for specific threshold values for the score or a single threshold value. These measures represent the *best achievable* measures when picking the best response from the list of candidates with a score that is larger or equal than the threshold. 

Alternately the evaluation can be carried out for specific ranks in the list instead of specific scores. This can also be done without specifying a score feature - in that case the existing order of the candidates will be used. 

## Init Time Parameters ##

This PR does not have any init time parameters.

## Run Time Parameters ##

NOTE: If a parameter of type String is "expandable" then it can contain variables like `$prop{some.java.property}` or `$env{ENVIRONMENT_VARIABLE}` which will be replaced by the corresponding java property or environment variable, if that exists. See [gate.Utils.replaceVariablesInString](http://jenkins.gate.ac.uk/job/GATE-Nightly/javadoc/gate/Utils.html#replaceVariablesInString(java.lang.String, java.lang.Object...))

* `addDocumentFeatures` (boolean, required, default: true): if this is true, then per-document evaluation measures will be added as document features. The document features will have the format: `evaluateTagging4Lists.response.<evaluation-id>.<annotationSet>.<annotationType>.<measureName>` where  `<evalation-id>` is the value of the `evaluationId` parameter, `<annotationSet>` is the annotation set name of the response set evaluated, `<annotationType>` is the key annotation type name or `[All]` for evaluation over all types micro-averaged, and `<measureName>` is the name of the evaluation measure. 
* `containingASNameAndType` (String, expandable, default: empty/not specified): if this is specified it must be of the form `ASName:Type` (the name of the annotation set, a colon, the annotation type) and these annotations will be used to restrict the key and response annotations used for the evaluation according to  the setting of `containmentType`. Note: only the list annotations in the response set are affected by this, the element/candidate annotations are included based on only the remaining list annotations!
* `containmentType` (One of OVERLAPPING, COEXTENSIVE, CONTAINING, default is OVERLAPPING): how the annotations specified in `containingASNameAndType` are used to filter the key, response and reference annotations. For example, if CONTAINING is specified, then any key, response or reference annotation that is contained in the span of of the containing annotation is used, but no others. 
* `edgeFeatureName` (String, expandable, required, no default): the name of the feature in each list annotation that contains the list of ids of the candidate/element response annotations. 
* `elementType` (String, expandable, required, no default): the annotation type of the element/candidate annotations.
* `evaluationId` (String, expandable, default is empty/not specified): The id or name of this evaluation. This id is shown in the output and included in all rows of the TSV files created and it is used as a part of the filename of every tsv file created. The final expanded evaluation id must not contain any characters which are not allowed as part as a file name, be especially careful with slashes which will be interpreted as part of the final output file path for the TSV files!
* `featureComparison` (One of FEATURE_EQUALITY or FEATURE_SUBSUMPTION): if features are specified, this controls who the feature values between target and response annotations are matched: if FEATURE_EQUALITY is specified, the values of features specified must match, if FEATURE_SUBSUMPTION is specified, only the features which actually occur in the target annotation must match.
* `featureNames` (List of String, required, default: the empty list): if this list contains one or more feature names, then a key and response annotation are compared according to the setting of the `featureComparison` parameter.  If this is an empty list, then no features at all are compared: a coextensive annotation will be correct and a overlapping annotation will be partially correct. 
* `keyASName` (String, expandable, default is empty, default annotation set): the annotation set that contains the target/key annotations.
* `keyType` (String, expandable, required, no default): the annotation type of the key annotations
* `listType` (String, expandable, required, no default): the annotation type of the list annotations
* `nilTreatment`: (One of NO_NILS, NIL_IS_ABSENT, NIL_CLUSTERS): [NOT IMPLEMENTED YET] How to handle NILs:
  * NO_NILS: no special treatment, all values are treated equally
  * NIL_IS_ABSENT: an annotation having the NIL value is treated as if that annotation would not be here at all. 
* `nilValue` (String, default is the empty String): a String that indicates a NIL value. If the first or only feature given in the `featureNames` list has that value, the annotation will be treated as a NIL according to the `nilTreatment`. 
* `outputASPrefix` (String, expandable, default is not to use an output annotation set): TBD
* `outputDirectoryUrl` (URL, default is not to create any additional output files): if this is specified, then the PR will create or overwrite files in the given directory that contain more detailed measures and couts than the output on standard output. See [[Output Files]] for more information.
* `outputDirectoryString` (String, expandable, default is not to create any additional output files): if this is specified, then the PR will create or overwrite files in the given directory that contain more detailed measures and counts than the output on standard output. See [[Output Files]] for more information. This parameter, unlike `outputDirectoryUrl` can contain string variables. Note that if both `outputDirectoryUrl` and `outputDirectoryString` are specified, the URL takes precedence. If neither of the two parameters are specified, no additional output is produced.
* `referenceASName` (String, expandable, default is not to use a reference annotation set): *NOTE: this is not supported yet and must be left empty!*
* `responseASName` (String, expandable, requried, empty means the default annotation set): teh annotation set containing the response annotations.
* `scoreFeatureName` (String, if empty, only evaluation by rank is possible): the name of a feature in the response annotations that contains a score (a value that can be converted to double). If that feature is specified then the evaluation will be done using the candidate lists sorted by the value of this feature.
* `scoreThreshold` (String, if empty, no specific single score threshold is used): if this is not empty then the value will be interpreted as a score and the evaluation will be done only for that score threshold. This parameter can be switched to `rankThreshold` to specify a rank threshold instead.
* `rankThreshold` (String, if empty, no specific single rank threshold is used): if this is not empty then the value will be interpreted as a rank and the evaluation will be done only for that rank threshold. 
`whichThresholds` (One of the values listed below, requried): specifies which thresholds to use for the evaluation by thresholds:
  * USE_TH_ALL: all scores that occur in any of the response annotations
  * USE_TH_ALLROUNDED: all scores that occur in any of the response annotations, rounded to two places after the decimal point. NOTE: the measures shown for one of these values may be different from what you get for the same value using USE_ALL or USE_11FROM0TO1, because this option not only chooses certain thresholds, but also changes the values of the scores it uses by rounding.
  * USE_TH11FROM0TO1: use the 11 values 0.0, 0.1, ... 1.0
  * USE_TH21FROM0TO1: use the 21 values 0.0, 0.05, 0.10, 0.15, ... 1,0
  * USE_RANKS_11FROM0TO10: use ranks 0,1,...,10 instead of scores for the evaluation output
  * USE_RANKS_11FROM0TO50: use ranks 0,5,10,15,..45,50 instead of scores 
  * USE_RANKS_11FROM0to100: use ranks 0,10,20,...,90,100
  * USE_RANKS_ALL: use all ranks found in any of the candidate lists

## Output TSV files

If an output directory URL or output directory string is specified, running this PR will create two tab-separated files with the names `<outputdirectory>/<evaluationId>.tsv` and `<outputdirectory>/<evaluationId>-matches.tsv`.

The `<evaluationId>.tsv` file has the following columns, followed by all the columns with the measures and counts:
* `evaluationId`: evaluationID specified for the PR. This allows to merge the TSV files of several evaluations into one file and later still identify which rows belong to which evaluation.
* `evaluationType`: one file can contain rows for different kinds of evaluation and the value in this column identifies which evaluation this row is about. See below for what each value means.
* `docName`: For some evaluations, the TSV file contains per-document statistics, this column contains the document name. Rows for statistics over all documents contain the value `[doc:all:micro]` for micro-averaged statistics, and `[doc:all:macro]` for macro-averaged (over documents) statistics.
* `setName`: the name of the response annotation set. This allows to combine rows in one file where annotations in different response sets are compared.
* `annotationType`: the annotation type if it is the same for both the key and response sets, or the annotation specification (as specified for the PR).
* `thresholdType`: if this row is one of several for varying score thresholds (`scores`) or for varying rank thresholds (`ranks`) or for a specific score (`score`) a specific rank (`rank`) or for the highest score (`score-best`) or the lowest rank (`rank-best`). If scores or ranks are not relevant at all, this will contain `none`.
* `threshold`: the threshold for the rank or score: some evaluations show the statistics for any response up to a certain threshold for the rank or score. If this is an integer, it is a rank threshold, if it is a float, it is a score threshold. In addition the following special values are used: `NaN` is used to identify a line where the best score is used for each list, no matter what the actual score is. `-Infinity` is used for rows with the smallest possible score threshold. The value Integer.MAX_VALUE (2147483647) is used for rows with the largest possible rank threshold.

The `<evaluationId-matches>.tsv` file has the following columns:
* `evaluationId`: as above 
* `evaluationType`: as above
* `annotationId`: the annotation id of the list annotation, to identify which annotation the row belongs to
* `docName`: as above
* `setName`: as above
* `annotationType`: as above
* `nrKeys`: the number of keys that overlap with the list annotation (in some situations this may be different from the number of keys that overlap with any of the candidate annotations)
* `rankOfStrictMatch`: the rank (0..nrCands-1) of the candidate with the lowest rank smaller than any other rank of a strict or partial match that is a strict match with any one of the keys. This is -1 if there is no strict match and for rows where there is no matching key.
* `rankOfPartialMatch`: the rank of the candidate with the lowest rank of a partial match. This is -1 if there is no partial match and for rows where there is no matching key.
* `scoreAtStrictMatch`: the value of the score feature for the candidate that had the strict match. This is `NaN` if there is a partial match but no strict match. -Infinity if there is no matching key or no strict and no partial match (so -Infinity is used for rows which are not used for the disambiguation accuracy statistics)
* `scoreAtPartialMatch`: same as `scoreAtStrictMatch` but for partial matches.