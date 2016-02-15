```java
// Before going through the documents:
List<String> evalTypes = new ArrayList<String>(); // annotation types for which to evaluate
evalTypes.add("Mention"); 
AnnotationTypeSpecs annotationTypeSpecs = new AnnotationTypeSpecs(evalTypes);
// The value Double.NaN is irrelevant for basic use. Could have specified any other value really.
EvalStatsTagging stats = new EvalStatsTagging4Score(Double.NaN);

// Then for each document (assuming the gold standard "Mention" annotations are
// in the "Key" set and the annotations to be evaluated are in the default set:
AnnotationDifferTagging differ = new AnnotationDifferTagging(
              doc.getAnnotations("Key").get("Mention"),
              doc.getAnnotations().get("Mention"),
              new HashSet(), // not needed since no features used for the comparison
              FeatureComparison.FEATURE_EQUALITY, // not used here
              annotationTypeSpecs
      );
stats.add(differ.getEvalStatsTagging);

// Finally, after all documents have been processed, get the measures:
System.out.println("F1.0 measure strict is "+stats.getFMeasureStrict(1.0));
// Or just print out the whole stats object
System.out.println(stats);

```