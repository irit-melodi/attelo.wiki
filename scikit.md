Transitioning from Orange to scikit-learn

## Plan

Rough work plan

0. noop
    1. model persistence (we get this for free; pickle)
1. replace
   1. core table management (rows, columns)
   2. reading table from file - svmlight format only
   3. naive bayes classifier
2. break  (mark for future repair)
   1. meta-features
   1. last decoder (needs metafeatures)
   1. maxent (hopefully more wrap simply)
   2. orange format files (irit-stac will have to stay pinned to master)
   3. perceptron (Pascal knows what he's doing)
3. ditch (mark for future replacement)
   1. classifiers: svm, majority
4. refactor - some things that sklearn does for us that we could maybe nuke outright
   1. enfolding
   2. cross validation
   3. scoring, confidence intervals, etc

## Issues

* inert/meta features in libsvm? (some features needed for decoding but not learning: edu ids, spans)

## Meta feature proposal

Attelo decoders need some information which hitherto have been implemented as meta-features (edu ids, edu spans), but which strictly speaking have nothing to do with classification and which may not have a way of being represented in the libsvm format (unknown)

This could be handled by 
* [YOLO'ing](http://en.wikipedia.org/wiki/YOLO_(motto)) them in as continuous features in a first instance (it would be somebody else's problem to map from numbers to edu ids)
* in the medium term, working out how to ignore these features so they don't skew our models

In the longer term, it may be good to have a reasonable story for how to use them. One idea would be to write meta features as a comment at the end of each instance, and to provide some headers to help interpret them.

```
# META grouping id1 id2 start1 end1 start2 end2
# SET 1 x y z
1 1:1 # a   a1  a2  1   2   2   3
0 1:2 # a   a1  a3  1   2   3   4
1 1:3 # a   a1  a4  1   2   4   5
0 1:1 # a   a2  a3  2   3   3   4
```

META identifies the tab-delimited meta features that follow each instance.
SET identifies the value associated with discrete features, starting from 1 (0 used for 'not present')

For relations, we would just use SET 0

```
# META grouping id1 id2 start1 end1 start2 end2
# SET 0 elaboration narration continuation
# SET 1 x y z
1 1:1 # a   a1  a2  1   2   2   3
0 1:2 # a   a1  a3  1   2   3   4
2 1:3 # a   a1  a4  1   2   4   5
0 1:1 # a   a2  a3  2   3   3   4
3 1:2 # a   a2  a4  2   3   4   5
```
## See also

https://github.com/kowey/attelo/issues/11