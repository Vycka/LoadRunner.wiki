Welcome to the LoadRunner wiki!

### TOC:
* [QuickIntro](QuickIntro)
* [LoadRunnerEngine configuration]:
  * [ILoadTestScenario](ILoadTestScenario)
  * [LoadRunnerParameters]:
    * [Limits] - Control thresholds which decide, how long LoadTest execution will run.
    * [SpeedStrategy] - Controls maximum allowed load by dampening executed iterations per second count
    * [ThreadingStrategy](IThreadingStrategy) - Control created & working thread count in LoadTest
  * [IResultsAggregator](IResultsAggregator)[] - LoadTest results aggregators, converting raw data into readable results
    * [Histogram aggregator] - TBC - Configurable with Dimensions/Metrics aggregator.
    * [Stream aggregator] - TBC
    * [JsonStream aggregator] - TBC
* Aggregator results:
  * [HistogramResultsRow]
  * [ResultsItemRow]
  * [ResultItemTotals]

