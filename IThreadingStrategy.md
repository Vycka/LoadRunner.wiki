IThreadingStrategy Represents logic mainly used to calculate for these metrics:
 * [Created thread count]
 * [Allowed concurrent working thread count]

By which LoadRunnerEngine will try to control LoadTest execution workflow.

## Existing strategies
[IncrementalThreadCount strategy](#incrementalthreadcount)

[IncrementalWorkingThreadCount strategy](#incrementalworkingthreadcount)

[SemiAutoThreadCount strategy](#semiautothreadcount)

[FixedThreadCount strategy](#fixedthreadcount)


[IThreadingStrategy interface](#ithreadingstrategy-interface)

### IncrementalThreadCount
IncrementalThreadCount strategy dictates, how much threads will be created and  working withing LoadTest execution time.
It will start execution with [initialThreadcount] created threads, and each time a [increaseTimePeriod] threshold hits, [increaseBatchSize] amount of new threads will be created for work.

```cs
/// <summary>
/// Increases Created and working thread count periodically within execution of LoadTest
/// </summary>
/// <param name="initialThreadcount">Initial Created thread count</param>
/// <param name="increaseTimePeriod">Delay before increasing created thread count by [increaseBatchSize]</param>
/// <param name="increaseBatchSize">Amount of threads to create after each [increaseTimePeriod] time is reached</param>
public IncrementalThreadCount(int initialThreadcount, TimeSpan increaseTimePeriod, int increaseBatchSize)
```

### IncrementalWorkingThreadCount
IncrementalThreadCount creates fixed amount of numbers, but limits max concurrent executions within them,
but load will still be balanced within all created threads.

```cs
/// <summary>
/// Creates fixed [createdThreadCount] amount of threads, and always balances iterations within all of them,
/// but limites concurrent-working-threads by provided rules
/// </summary>
/// <param name="createdThreadCount">Fixed amount of threads to create</param>
/// <param name="initialWorkingThreadCount">Initial amount of concurrent-working-threads</param>
/// <param name="increaseTimePeriod">After what duration concurrent-working-thread limit will be increased by [increaseBatchSize]</param>
/// <param name="increaseBatchSize">How much concurrent-working-thread count will be increased each time the [increaseTimePeriod] hits</param>
public IncrementalWorkingThreadCount(int createdThreadCount, int initialWorkingThreadCount, TimeSpan increaseTimePeriod, int increaseBatchSize)
```

### SemiAutoThreadCount
It can be used as a fixed amount of thread count to use by providing the same [minThreadCount] and [maxThreadCount].
But the main purpose of it is to create new working thread count gradually.

It might be useful when combining with IncrementalSpeedStrategy

```cs
/// <summary>
/// Initially creates [minThreadCount].
/// if within LoadTest execution there are no idle threads available to work, but oter limitations alow new iteration to be enqueued
/// A new threads will be gradually increased, until there is no need for new threads or [maxThreadCount] limit was reached
/// </summary>
/// <param name="minThreadCount">initial thread count to create</param>
/// <param name="maxThreadCount">Maximum alowed thread count to be created within LoadTest execution</param>
public SemiAutoThreadCount(int minThreadCount, int maxThreadCount)
```

### FixedThreadCount
Keep created/working thread counts always fixed.

```cs
public FixedThreadCount(int createdThreadCount, int workingThreadCount)
```

### IThreadingStrategy Interface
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