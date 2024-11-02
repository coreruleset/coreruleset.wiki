### Discussion

@airween
@matte4p
@dune73
@fzipi
@azurit
@redxanadu

- We presented back the new go-ftw version with quantitative tests.
- There was a discussion about how to optimize the execution, and when to run it in the pipeline.

## Working session

1. We start by getting the numbers of the script version
1. Compare the results of the run with the new compiled version
1. Try to find differences, and if the numbers are around the same
1. Once we have the numbers, we identify possible fixes for the go-ftw engine.

## Numbers are good, what now

1. We need to setup a base number for false positives. Run 10K, 100K, 300K and 1M and set the expected numbers. Numbers might be per-language.
1. Publish the number, it will probably be defined by version?