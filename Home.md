Welcome to the LoadRunner wiki!

### TOC:
* [QuickIntro](QuickIntro)
* [LoadRunnerEngine configuration]:
  * [ILoadTestScenario](ILoadTestScenario)

  * [LoadRunnerParameters]:
    * [Limits] - Control thresholds which decide, how long LoadTest execution will run.

    * [SpeedStrategy] - Controls maximum allowed load by dampening executed iterations per second count
      * [FixedSpeed] - Fixed speed throughout whole test
      * [IncrementalSpeed] - Increase speed gradually.
      * [ListOfSpeed] - Fixed table of speeds.
    * [ThreadingStrategy](IThreadingStrategy) - Control created & working thread count in LoadTest
      * [FixedThreadCount] - Fixed created thread count.
      * [IncrementalThreadCount] - Increase created/working thread count incrementally.
      * [IncrementalWorkingThreadCount] - Increase working thread count incrementally, but always keep fixed amount of created threads.
      * [ListOfCounts] - RnD strategy - fixed table of thread counts.
      * [SemiAutoThreadCount] - Keeps worker thread count between defined Min/Max values. Usable when limiting execution with SpeedStrategy.
  * [IResultsAggregator](IResultsAggregator)[] - LoadTest results aggregators, converting raw data into readable results
    * [Histogram aggregator] - TBC - Configurable with Dimensions/Metrics aggregator.
    * [Stream aggregator] - TBC
    * [JsonStream aggregator] - TBC
* Aggregator results:
  * [HistogramResultsRow]
  * [ResultsItemRow]
  * [ResultItemTotals]

