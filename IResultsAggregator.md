# **Aggregator defined below is [Obsolete]. Use barely documented HistogramAggregator [AggregationSetup.cs](/Vycka/LoadRunner/blob/master/demo/AggregationSetup.cs)**

* IResultsAggregator receives raw results from each Iteration via [TestContextResult], and aggregates results into more readable format. 
* Any number of aggregators can be registered to LoadRunnerEngine.
* Histogram results can be exported to CSV using [HistogramCsvExport](src/Viki.LoadRunner.Engine/Utils/HistogramCsvExport.cs) util.

## Existing [IResultsAggregator] types

* [HistogramResultsAggregator](#histogramresultsaggregator)
* [TimeHistogramResultsAggregator](#timehistogramresultsaggregator)
* [TotalsResultsAgreggator](#totalsresultsagreggator)

* [IResultsAggregator](#iresultsaggregator)

### HistogramResultsAggregator
* Generic HistogramResultsAggregator. It groups results by provided [groupByKeyCalculatorFunction].

```cs
/// <summary>
/// Aggregates results, grouping them by [groupByKeyCalculatorFunction]
/// </summary>
/// <param name="groupByKeyCalculatorFunction">Function to calculate GroupBy Key</param>
public HistogramResultsAggregator(Func<TestContextResult, object> groupByKeyCalculatorFunction);

public IEnumerable<HistogramResultRow> GetResults();
```
### TimeHistogramResultsAggregator

```cs
/// <summary>
/// Groups results by test execution time in provided [aggregationTimeInterval] time periods
/// </summary>
/// <param name="aggregationTimeInterval">Time interval to group results by</param>
public TimeHistogramResultsAggregator(TimeSpan aggregationTimeInterval);

/// <summary>
/// Groups results by test execution time and secondary aggregation function
/// </summary>
/// <param name="aggregationTimeInterval">Time interval to group results by</param>
/// <param name="subGroupByKeyCalculatorFunction">Secondary aggregation function</param>
public TimeHistogramResultsAggregator(TimeSpan aggregationTimeInterval, Func<TestContextResult, string> subGroupByKeyCalculatorFunction);

public IEnumerable<HistogramResultRow> GetResults();
```

### TotalsResultsAgreggator

```cs
/// <summary>
/// Calculates totals without doing any aggregations
/// </summary>
public TotalsResultsAggregator();

public ResultsContainer GetResults();
```
```
{
  "Results": [
    {
      "Name": "SYS_ITERATION_END",
      "MomentMin": "00:00:00.0503860",
      "MomentMax": "00:00:00.1240018",
      "MomentAvg": "00:00:00.0750000",
      "SummedMin": "00:00:00.0503860",
      "SummedMax": "00:00:00.1240018",
      "SummedAvg": "00:00:00.0750000",
      "SuccessIterationsPerSec": 188.45043976030578,
      "Count": 5668,
      "ErrorRatio": 0.0,
      "ErrorCount": 0
    }
  ],
  "Totals": {
    "TotalIterationsStartedCount": 5668,
    "TotalSuccessfulIterationCount": 5668,
    "TotalFailedIterationCount": 0,
    "TotalDuration": "00:00:30.0768733",
    "AverageWorkingThreads": 19.668842625264645,
    "IterationErrorsRatio": 0.0,
    "SuccessIterationsPerSec": 188.45043976030578,
    "IterationSetupErrorCount": 0,
    "IterationTearDownErrorCount": 0
  }
}
```

### IResultsAggregator

```cs
public interface IResultsAggregator
{
    /// <summary>
    /// Results from all running threads will be poured into this one.
    /// Avoid throwing exceptions outside, unless you want to stop the test
    /// </summary>
    void TestContextResultReceived(TestContextResult result);

    /// <summary>
    /// Signals aggregator, that new test execution is about to begin
    /// So aggregator can reset stats if needed.
    /// </summary>
    void Begin(DateTime testBeginTime);

    /// <summary>
    /// Signals aggregator, that new test execution is ended and stats aggregation is finished
    /// </summary>
    void End();
}
```