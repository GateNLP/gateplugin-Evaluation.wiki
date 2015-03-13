# For the EvaluationTagging PR 

When an output annotation set prefix is specified, the EvaluationTagging PR will create the following annotation sets:
* `<prefix>-Res`: this set contains "indicator annotations" for the response set, i.e. annotations where the type indicates if a response was correct strict, correct partial, missing, spurious etc.
* `<prefix>-Ref`: this set contains indicator annotations for the reference set, if a reference set was specified. 
* `<prefix>-Diff`: this set contains indicator annotations for the differences between the reference and response annotations, e.g. an indicator annotation may indicate that what was a missing annotation in the reference set is a correct partial annotation in the response set.

Indicator annotations for the response set and reference sets have a suffix of the form `<originalType>_XY` where `XY` is one of the following:
* `CS` - correct strict
* `CP` - correct partial
* `IS` - incorrect strict
* `IP` - incorrect partial
* `ML` - missing lenient
* `SL` - spurious lenient

Indicator annotations for changes between the reference and response set have the form `_XA_XB`, with `XA` indicating the correctness in the reference set and `XB` indicating the correctness in the response set, e.g. `_CS_IP`. In addition to the values listed above there is the additional value `A` which indicates absence of a spurious annotation, so e.g. `_SL_A` indicates that there is a spurious annotation in the reference set which has gone in the response set. 
