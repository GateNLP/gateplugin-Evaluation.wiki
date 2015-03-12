# For the EvaluationTagging PR 

When an output annotation set is specified, the EvaluationTagging PR will create annotations that
indicate locations where the responses are correct, missing, spurious etc. If there is also a reference
set, then additional annotations will indicate where the reference annotations are correct, missing etc. and
in addition there will be annotations for each change between the reference and the response set, e.g. a change from a strict correct reference annotation to a strict partial response annotation. This is done by setting the annotation type to the original annotation type with a suffix that indicates the correctness or change in correctness.

Indicator annotations for the response set have a suffix of the form `_Res_XY` where `XY` is one of the following:
* `CS` - correct strict
* `CP` - correct partial
* `IS` - incorrect strict
* `IP` - incorrect partial
* `ML` - missing lenient
* `SL` - spurious lenient

Indicator annotations for the reference set have a suffix of the form `_Ref_XY` where `XY` is the same as for the response set.

Indicator annotations for changes between the reference and response set have the form `_XA_XB`, with `XA` indicating the correctness in the reference set and `XB` indicating the correctness in the response set, e.g. `_CS_IP`. In addition to the values listed above there is the additional value `A` which indicates absence of a spurious annotation, so e.g. `_SL_A` indicates that there is a spurious annotation in the reference set which has gone in the response set. 
