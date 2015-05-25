NOTE: THE TEXT BELOW IS JUST A PLAN, NOT IMPLEMENTED YET!

This is similar to the GATE gate.util.ClassificationMeasures class in that it tries to evaluate the agreement between the annotations in two sets with regard to the value in a feature. However, there are important changes in how the  AnnotationDifferClassification class behaves in details:

* Like the AnnotationDifferTagging class, it only does the actual comparison of the annotations and remembers the locations where annotations agree or disagree, but the actual counts are are kept in a separate class, the EvalStatsClassification class, see below.
* The agreement is measured for coextensive and overlapping annotations (the old class only considered coextensive annotations)
* The new class specifically defines which of the two sets is treated as the target set and which as the response set.
* The old class ignored cases where an annotation that occurred in one set was missing in the other set. The new class treats that situation in the following way:
  * If there is no response annotation for a target, this is treated like a response with a special "missing value" (internally represented as a special Object, printed as "[MISSING]") 
  * If there is a response annotation where there is no target annotation, then the response annotation is ignored for the calculation of agreement, but still counted as "spurious". 
* If there are several target annotations that overlap, at the moment the class will throw an exception as it does not support this situation yet. A correct way to support this would be to match each response to that target with which it agrees most.
* If there are several response annotations for a target annotation, then this is regarded as disagreement where the response is a special "multiple responses"  value (internally represented as a special Object, printed as "[MULTI]") 
* Like the AnnotationDifferTagging class, the AnnotationDifferClassification class has methods to create annotations in some annotation set that contain information about agreeing or non-agreeing pairs, and in addition annotations that represent the MISSING and MULTI response situations.
* All counts and measures are accessible from an EvalStatsClassification obejct.

UPDATE: the AnnotationDifferClassification class should not do all that work - the actual tracking of counts, calculation of measures should be handled by EvalStatsClassification and related classes. The "by threshold" class should represent score-based ROC curves instead of P/R curves as for tagging. 