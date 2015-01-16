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

## See also

https://github.com/kowey/attelo/issues/11