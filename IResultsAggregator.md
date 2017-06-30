* IResultsAggregator receives raw results from each iteration via [TestContextResult]
** It's main purpose is to aggregate raw measurements into more business-understandable format. 
* Any number of aggregators can be registered to LoadRunnerEngine.

* Histogram results can be exported to CSV using [HistogramCsvExport](src/Viki.LoadRunner.Engine/Utils/HistogramCsvExport.cs) util.

## [IResultsAggregator] implementations

* [HistogramAggregator](#histogramaggregator)
*
* [StreamAggregator](#streamaggregator)
* [JsonStreamAggregator (PoC)](#jsonstreamaggregator)
* [IResultsAggregator interface](#iresultsaggregator)

### HistogramAggregator
```cs
/// <summary>
/// Modular 2D grid histogram aggregator/builder. Use Add() method to register concrete IDiminension's & IMetric's
/// </summary>
public class HistogramAggregator : IResultsAggregator
{
    /// <summary>
    /// Register dimension (aka X value)
    /// Each registered dimension will become part of composite key for aggregation.
    /// Think of each dimension as part of GROUP BY key.
    /// </summary>
    /// <param name="dimension">dimension object</param>
    /// <returns>Current HistogramAggregator instance</returns>
    public HistogramAggregator Add(IDimension dimension);

    /// <summary>
    /// Register metric (aka Y value)
    /// Rows grouped by provided dimensions will be aggregated with registered metrics.
    /// <param name="metric">metric object</param>
    /// </summary>
    /// <returns>Current HistogramAggregator instance</return
    public HistogramAggregator Add(IMetric metricTemplate);

    /// <summary>
    /// Ignore column when building results
    /// </summary>
    /// <param name="columnName">Column name to ignore</param>
    /// <returns>Current HistogramAggregator instance</returns>
    public HistogramAggregator Ignore(string columnName)

    /// <summary>
    /// Rename result columns to desired names
    /// </summary>
    /// <param name="sourceColumnName">source column name</param>
    /// <param name="alias">Name to replace it with</param>
    /// <returns>Current HistogramAggregator instance</returns>
    public HistogramAggregator Alias(string sourceColumnName, string alias)

    /// <summary>
    /// Builds results into object having collumn names array  2d array data grid
    /// </summary>
    public HistogramResults BuildResults()

    /// <summary>
    /// Builds dynamic results objects list, where each object has property name equal to column name.
    /// Result serialized to JSON it would produce output, which compatible with online JSON -> CSV converters.
    /// </summary>
    public IEnumerable<object> BuildResultsObjects()
}
```

### StreamAggregator
### JsonStreamAggregator PoC

### IResultsAggregator

```cs
    /// <summary>
    /// This interface defines handling of raw results received from ongoing test.
    /// </summary>
    /// <remarks>Aggregators are expected to contain their errors.
    /// Thrown exceptions will break test execution.</remarks>
    public interface IResultsAggregator
    {
        /// <summary>
        /// Signals aggregator, that new test execution is about to begin
        /// Aggregator can reset stats here if needed.
        /// </summary>
        void Begin();

        /// <summary>
        /// Results from all running threads will be poured into this one.
        /// </summary>
        void TestContextResultReceived(IResult result);

        /// <summary>
        /// Signals aggregator, that test execion has ended and all meassurements have been delivered.
        /// </summary>
        void End();
    }
```