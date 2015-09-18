IThreadingStrategy Represents logic mainly used to calculate for these metrics:
 * [Created thread Count]
 * [Allowed concurrent working thread count]

By which LoadRunnerEngine will try to control LoadTest execution workflow.

```cs
public interface IThreadingStrategy
{
    /// <summary>
    /// Initial count of threads to be initialized (And ScenarioSetup() executed) before LoadTest is started
    /// </summary>
    int InitialThreadCount { get; }

    /// <summary>
    /// Amount of threads to create each time when created thread count is less than GetAllowedCreatedThreadCount()
    /// </summary>
    /// 
    int ThreadCreateBatchSize { get; }

    /// <summary>
    /// Max allowed working thread count. (It can be smaller than GetAllowedCreatedThreadCount)
    /// This allows scenarios, where each ILoadTestScenario instance would represent different user,
    /// and then it's required that only 5 users at the time would do requests, but have these calls spread through 10 users (10 created threads)
    /// </summary>
    int GetAllowedMaxWorkingThreadCount(TimeSpan testExecutionTime, WorkerThreadStats workerThreadStats);

    /// <summary>
    /// Get Allowed count of threads to be created
    /// * Increasing its value, new threads will be created.
    /// * Decreasing its value, existing threads will be stopped and disposed
    /// </summary>
    int GetAllowedCreatedThreadCount(TimeSpan testExecutionTime, WorkerThreadStats workerThreadStats);
}
```