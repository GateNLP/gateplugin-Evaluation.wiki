This makes an attempt to give an exact definition of all the counts and measures the plugin calculates.

# EvaluateTagging #

The counts and measures are based on the comparison of annotations in a target annotation set (also known as key annotation set or "gold" annotation set with the annotations in a response anntoation set (usually annotations produced by an algorithm). The assumption is that the response annotations should match the target annotations as closely as possible and the counts and evaluation measures try to measure how close that match actually is. 

In GATE it is possible to have any number of annotations over any range of characters, and annotations can overlap arbitrarily, which also is true for the target and response annotations. So it is possible that e.g. there are two identical annotations in the response set for one target annotation, or four overlapping response annotations for two overlapping target annotations. 

The overall strategy of the matching process for the EvaluateTagging task is as follows:
* for each target annotation, find the best strict match. 
* if no strict match is found, find the best partial match.
* if a match was found for a target, that target and its match are not considered for any other matches any more
* if there is a coextensive response for a target which does not match, this is a strict incorrect match and both that target and response are not considered any more
* if there is an overlapping response for a target which does not match, this is a partial incorrect match and both that target and response are not cosidered any more
* if there is a target with no response, this is a true missing response
* if there is a response where there is no target, this is a true spurious response

To keep the names compatible with the AnnotationDiffer and QA components in GATE, we distinguish between "missing" and "true missing" responses and between "spurious" and "true spurious" responses. 
* a spurious response is any response that does not match a target, which includes incorrect responses
* a true spurious response is a response that is not correct or incorrect
* a missing response is any target location for which there is no matching response, which includes incorrect responses
* a true missing response is any target location for which there is no response, which does not include incorrect responses.


* 