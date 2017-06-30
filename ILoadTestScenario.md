`ILoadTestScenario` is a template for defining LoadTest scenario. Each worker-thread will create its own `ILoadTestScenario` instance and will keep it persistent until working-thread is stopped.

### Full implementation example
```cs
public class TestScenario : ILoadTestScenario
{
    private static readonly Random Random = new Random(42);

    public void ScenarioSetup(ITestContext testContext)
    {
        Debug.WriteLine("ScenarioSetup Executes on thread creation");
        Debug.WriteLine("Exceptions here are not handled!");
    }

    public void IterationSetup(ITestContext testContext)
    {
        Debug.WriteLine("IterationSetup is executed before each ExecuteScenario call");

        if (Random.Next(100) % 50 == 0)
            throw new Exception("2% error chance for testing");
    }

    public void ExecuteScenario(ITestContext testContext)
    {
        Debug.WriteLine(
            "ExecuteScenario defines single iteration for load test scenario, " +
            "It is called after each successful IterationSetup call. " +
            "Execution time is measured only for this function" +
            "You can use testContext.Checkpoint() function to mark points, " +
            "where time should be measured"
        );
        Thread.Sleep(Random.Next(4000));

        // [Iteration Begin Checkpoint] -- [First Checkpoint]
        testContext.Checkpoint("First Checkpoint");

        if (Random.Next(100) % 10 == 0)
            throw new Exception("10% error chance for testing");

        // [First Checkpoint] -- [Last Checkpoint]
        testContext.Checkpoint("Last Checkpoint");

        Thread.Sleep(Random.Next(1000));

        if (Random.Next(100) % 100 == 0)
            throw new Exception("1% error chance for testing");
    }
    // [Last Checkpoint] -- [SYS_ITERATION_END]

    public void IterationTearDown(ITestContext testContext)
    {
        Debug.WriteLine("IterationTearDown is executed each time after ExecuteScenario iteration is finished.");
        Debug.WriteLine("It is also executed even when IterationSetup or ExecuteScenario fails");

        if (Random.Next(100) % 25 == 0)
            throw new Exception("4% error chance for testing");
    }

    public void ScenarioTearDown(ITestContext testContext)
    {
        Debug.WriteLine("ScenarioTearDown is called only once before object is destroyed");
        Debug.WriteLine("Exceptions here are not handled!");

        Debug.WriteLine("Usually ScenarioTearDown is called for all objects, when LoadTest is over");
        Debug.WriteLine("Unless worker-thread count is lowered by IThreadingStrategy, and thread is stopped because of that");
        Debug.WriteLine("Though currently none of provided ThreadingStrategies lowers thread-count");
    }
}
```

### Checkpoint
 * [ICheckpoint details](IResultsAggregator#icheckpoint-interface)

### LoadTestScenarioValidator
Tool for testing and debugging provided `ILoadTestScenario`.
This tool executes single iteration from `ScenarioSetup` to `ScenarioTearDown` for provided ILoadTestScenario.
However, errors are not handled on purpose, to help identify potential problems with `ILoadTestScenario`.

```cs
/// <summary>
/// Validates ILoadTest scenario correctness by executing single test iteration
/// from ScenarioSetup to ScenarioTearDown on the same thread.
/// Exceptions are not handled on purpose to ease problem identification while developing.
/// </summary>
/// <param name="loadTestScenario">ILoadTestScenario object</param>
/// <returns>Raw result from single iteration</returns>
public static TestContextResult Validate(ILoadTestScenario loadTestScenario)
```
### LoadTestBase
`LoadTestBase` is a premade alternative to save up some lines of code.
```cs
public abstract class LoadTestBase : ILoadTestScenario
{
    public virtual void ScenarioSetup(ITestContext testContext)
    {
    }

    public virtual void IterationSetup(ITestContext testContext)
    {
    }

    public abstract void ExecuteScenario(ITestContext testContext);

    public virtual void IterationTearDown(ITestContext testContext)
    {
    }

    public virtual void ScenarioTearDown(ITestContext testContext)
    {
    }
}
```