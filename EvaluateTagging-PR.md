TBD

## Init Time Parameters ##

No init time parameters.

## Run Time Parameters ##

* `annotationType` (List of String, required, no default): The annotation types of the annotations to be evaluated. Only annotations of these types from the key, response and reference annotation are used for the evaluation. At least one annotation type must be specified, if more than one is given, then the evaluation will be done for 
  * each type seperately
  * over all types, micro averaged
  * over all types, macro averaged
* `byValueFeatureNames` (List of String, default: do not use): [NOT YET IMPLEMENTED] A list of feature names. If this list is non-empty, then the evaluation will be broken down by each combination of values that occurs in any of these features, including the null/absent value.
* `containingASNameAndType` (String, default: empty/not specified): if this is specified it must be of the form `ASName:Type` (the name of the annotation set, a colon, the annotation type) and these annotations will be used to restrict the key, response, and reference annotations used for the evaluation according to  the setting of `containmentType`. 
* `containmentType` (One of OVERLAPPING, COEXTENSIVE, CONTAINING, default is OVERLAPPING): how the annotations specified in `containingASNameAndType` are used to filter the key, response and reference annotations. For example, if CONTAINING is specified, then any key, response or reference annotation that is contained in the span of of the containing annotation is used, but no others. 
* `evaluationId` (String, default is empty/not specified): The id or name of this evaluation. This id is shown in the output and included in all rows of the TSV files created and it is used as a part of the filename of every tsv file created. See ((TBD)).
* `featureNameNilCluster` (String, default is not specified): [NOT IMPLEMENTED YET] This is the name of a feature that contains the NIL label/cluster id if the annotation is a NIL. 
* `nilValue` (String, default is the empty String): a String that indicates a NIL value. If the first or only feature given in the `featureNames` list has that value, the annotation will be treated as a NIL according to the `nilTreatment`. 
