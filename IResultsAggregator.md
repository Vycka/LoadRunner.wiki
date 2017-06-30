* IResultsAggregator receives raw results from each iteration via [IResult] object
** It's main purpose is to aggregate raw measurements into more business-understandable metrics. 
* Any number of aggregators can be registered to LoadRunnerEngine.

* Histogram results can be exported to CSV using [HistogramCsvExport](src/Viki.LoadRunner.Engine/Utils/HistogramCsvExport.cs) util.

## Interface

* [IResultsAggregator interface](#iresultsaggregator-interface)
* [IResult interface](#iresult-interface)
* [ICheckpoint interface](#icheckpoint-interface)
* [IIterationMetadata&lt;TUserData&gt; interface](#iiterationmetadatatuserdata-interface)

## Implementations

* [HistogramAggregator](#histogramaggregator)
* [StreamAggregator](#streamaggregator)
* [JsonStreamAggregator (PoC)](#jsonstreamaggregator)

### IResultsAggregator interface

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

### IResult interface

```cs
/// <summary>
/// IResult defines meassurement data structure
/// this can be seen as fundamental raw data.
/// Only the list of these IResult's are needed for meassured data aggregation.
/// </summary>
public interface IResult : IIterationMetadata<object>
{
    /// <summary>
    /// All checkpoints containing meassurements from whole iteration
    /// </summary>
    ICheckpoint[] Checkpoints { get; }

    /// <summary>
    /// It contains value when this iteration started (relative to LoadTest start)
    /// </summary>
    TimeSpan IterationStarted { get;  }

    /// <summary>
    /// It contains value when this iteration ended (relative to LoadTest start)
    /// </summary>
    TimeSpan IterationFinished { get; }

    /// <summary>
    /// Count of currently created worker threads at the end of this iteration
    /// This value will be set at the [IterationFinished] moment.
    /// </summary>
    int CreatedThreads { get; }

    /// <summary>
    /// Count of currently working worker threads at the end of this iteration
    /// This value will be set at the [IterationFinished] moment.
    /// </summary>
    int WorkingThreads { get; }
}
```
### ICheckpoint interface

```cs
/// <summary>
/// Checkpoint acts as meassurement point in test iteration
/// In successful iteration - ResultContext will contain 4 system checkpoints:
/// 
/// # Checkpoint.IterationSetupCheckpointName
///  * Created before calling ScenarioSetup()
/// # Checkpoint.IterationStartCheckpointName
///  * Created before starting ExecuteScenario()
///  * Also at this time the timer will get started
/// # Checkpoint.IterationEndCheckpointName
///  * Created after successful ExecuteScenario() execution
///  * It will contain total ExecuteScenario() execution time
///  * Failed iterations won't have this checkpoint.
///  * Timer will also stop here
/// # Checkpoint.IterationTearDownCheckpointName
///  * Created before calling IterationTearDown()
/// 
/// If there is unhandled exception in Setup, Execute or Teardown steps, it will get logged to the last created checkpoint.
///  * E.g. if test fails in the middle of ExecuteScenario() and there are no custom checkpoints defined. Error will get logged to [Checkpoint.IterationStartCheckpointName] checkpoint.
/// </summary>
public interface ICheckpoint
{
    /// <summary>
    /// Name of checkpoint
    /// </summary>
    string Name { get; }

    /// <summary>
    /// Timepint of iteration when checkpoint was taken
    /// </summary>
    TimeSpan TimePoint { get; }

    /// <summary>
    /// If executed code below checkpoint creation throws error.
    /// Last previously created checkpoint will have this property set with thrown exception.
    /// </summary>
    Exception Error { get; }
}
```

### IIterationMetadata&lt;TUserData&gt; interface

```cs
/// <summary>
/// Only iteration metadata containing values (no meassurements)
/// </summary>
/// <typeparam name="TUserData">type of UserData it will carry</typeparam>
public interface IIterationMetadata<TUserData>
{
    /// <summary>
    /// Unique Iteration ID withing all worker-threads (Starts from zero)
    /// [Tip: If scenario fits - this reference ID can be used as index for test-data datasources]
    /// </summary>
    int GlobalIterationId { get; }

    /// <summary>
    /// Unique Iteration ID withing current instance of ILoadTestScenario (Starts from zero)
    /// [Tip: If scenario fits - this reference ID can be used as index for test-data datasources]
    /// </summary>
    int ThreadIterationId { get; }

    /// <summary>
    /// Unique worker-thread ID. It will stay the same throughout all ILoadTestScenario instance lifetime (Starts from zero)
    /// [Tip: If scenario fits - this reference ID can be used as index for test-data datasources]
    /// </summary>
    int ThreadId { get; }

    /// <summary>
    /// Field mainly used for passing data from test iteration to custom aggregation.
    /// </summary>
    TUserData UserData { get; set; }
}
```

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