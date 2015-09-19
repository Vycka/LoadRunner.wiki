Welcome to the LoadRunner wiki!

### TOC:
* [Readme.md](../blob/master/README.md) - QuickIntro
* [LoadRunnerEngine configuration]:
  * [ILoadTestScenario](ILoadTestScenario)
  * [LoadRunnerParameters]:
    * [Limits] - Control thresholds which decide, how long LoadTest execution will run.
    * [SpeedStrategy] - Controls maximum allowed load by dampening executed iterations per second count
    * [ThreadingStrategy](IThreadingStrategy) - Control created & working thread count in LoadTest
  * [IResultsAggregator](IResultsAggregator)[] - LoadTest results aggregators, converting raw data into readable results
* Aggregator results:
  * [HistogramResultsRow]
  * [ResultsItemRow]
  * [ResultItemTotals]

