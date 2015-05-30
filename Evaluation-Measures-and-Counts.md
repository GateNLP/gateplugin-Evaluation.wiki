This makes an attempt to give an exact definition of all the counts and measures the plugin calculates.

# EvaluateTagging #

The counts and measures are based on the comparison of annotations in a target annotation set (also known as key annotation set or "gold" annotation set with the annotations in a response anntoation set (usually annotations produced by an algorithm). The assumption is that the response annotations should match the target annotations as closely as possible and the counts and evaluation measures try to measure how close that match actually is. 

In GATE it is possible to have any number of annotations over any range of characters, and annotations can overlap arbitrarily, which also is true for the target and response annotations. So it is possible that e.g. there are two identical annotations in the response set for one target annotation, or four overlapping response annotations for two overlapping target annotations. 

The overall strategy of the matching process for the EvaluateTagging task is as follows:
* for each "unused" target annotation (one for which did not find a best match already), find the best strict match. 
* if no strict match is found, find the best partial match.
* if a match was found for a target, that target and its match are not considered for any other matches any more - the target is now used for a match and not an "unused" target any more.
* if there is a coextensive response for a target which does not match, this is a strict incorrect match and both that target and response are not considered any more
* if there is an overlapping response for a target which does not match, this is a partial incorrect match and both that target and response are not cosidered any more
* if there is a target with no response, this is a true missing response
* if there is a response where there is no target, this is a true spurious response

There are two factors involved in the comparison of a response annotation to a target annotation: 
* whether the spans of the two annotations are exactly the same ("coextensive"), overlapping, or not overlapping. If annotations are coextensive then the comparison is done in a "strict way", if the annotations are overlapping then the comparison is done in a "lenient" way. If an annotation is overlapping but not coextensive then this is called "partial".
* whether the annotation type and, if specified, their features are equal. If one or more feature names are specified, then the exact way of how the test for equality is carried out depends on the `featureComparison` parameter: if it is `FEATURE_EQUALITY` then the features specified must all be equal between the two annotations. if it is `FEATURE_SUBSUMPTION` then those of the specified features which actually occur in the target must be equal to the response features. The annotation types of response and target annotations must always be identical. If there is equality, the response annotation is said to "match" the target annotation.

Based on these two factors, a response can "match" in a "strict" way (this is called a correctStrict) or not match in a strict way (this is called a incorrectStrict), or it can match in a "partial" way (this is called correctPartial) etc. 

To keep the names compatible with the AnnotationDiffer and QA components in GATE, we distinguish between "missing" and "true missing" responses and between "spurious" and "true spurious" responses. 
* a spurious response is any response that does not match a target, which includes incorrect responses
* a true spurious response is a response that is not correct or incorrect
* a missing response is any target location for which there is no matching response, which includes incorrect responses
* a true missing response is any target location for which there is no response, which does not include incorrect responses.

List of all the measures and counts:
* `targets`: the number of target/key/"gold" annotations ("targets")
* `responses`: the number of response annotations ("responses")
* `correctStrict`: the number of responses which strictly match an unused target
* `correctPartial`: the number of responses which partially match an unused target
* `incorrectStrict`: the number of responses which are coextensive with an unused target but do not match it
* `incorrectPartial`: the number of responses which are overlapping with an unused target but do not match it
* `missingStrict`: the number of targets for which no correct strict response exists
* `trueMissingStrict`: the number of targets for which no correct strict or incorrect strict response exists
* `missingLenient`: the number of targets for which no correct strict or correct partial response exists
* `trueMissingLenient`: the number of targets for which no correct strict, correct partial, incorrect strict or incorrect partial response exists 
* `spuriousStrict`: the number of responses which are not correct strict 
* `trueSpuriousStrict`: the number of responses which are not correct strict or incorrect strict
* `spuriousLenient`: the number of responses which are not correct strict or correct partial
* `trueSpuriousLenient`: the number of responses which are not correct strict or correct partial or incorrect strict or incorrect partial
* `singleCorrectStrict`: the number of correct strict responses which do not overlap with any spurious response for their target. This is used to calculate accuracy and making sure that there is no spurious response too prevents responses to get counted as correct where the system created more than one or all possible responses.
* `singleCorrectLenient`: the number of correct strict or correct partial responses which do not overlap with any spurious response for their target.
* `precisionStrict`: proportion of responses that are correct strict. If there are no responses, precision is 1.0 if there are no targets and 0.0 otherwise.
* `recallStrict`: proportion of targets that are correct strict. If there are no targets, recall is 1.0 if there are no responses and 0.0 otherwise.
* `FMeasureStrict`: The weighted harmonic mean between `precisionStrict` and `recallStrict`. When using the API, it is possible to specify the weight `beta`, the default for `beta` used in the output of the PR is 1.0. If both `precisionStrict` and `recallStrict` are zero, then this is defined to be 0.0.
* `singleCorrectAccuracyStrict`: the proportion of targets that have singleCorrectStrict responses. If there are no targets this is defined to be 0.0.
* `precisionLenient`: proportion of responses that are correct strict or correct partial. If there are no responses, precision is 1.0 if there are no targets and 0.0 otherwise.
* `recallLenient`: proportion of targets that are correct strict or correct partial. If there are no targets, recall is 1.0 if there are no responses and 0.0 otherwise.
* `FMeasureLenient`: The weighted harmonic mean between `precisionStrict` and `recallStrict`. When using the API, it is possible to specify the weight `beta`, the default for `beta` used in the output of the PR is 1.0. If both `precisionLenient` and `recallLenient` are zero, then this is defined to be 0.0.
* `singleCorrectAccuracyLenient`: the proportion of targets that have `singleCorrectLenient` responses. If there are no targets this is defined to be 0.0.
