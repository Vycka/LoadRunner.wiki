```cs
/// <summary>
/// LoadRunner engine configuration root
/// </summary>
public interface ILoadRunnerSettings
{
    /// <summary>
    /// Limits defines Test-stopping related parameters
    /// </summary>
    ExecutionLimits Limits { get; }

    /// <summary>
    /// SpeedStrategy defines limitations related to executed iteration-per-second capping
    /// </summary>
    ISpeedStrategy SpeedStrategy { get; }

    /// <summary>
    /// ThreadingStrategy Defines Created and Working parallel thread count throughout the LoadTest
    /// </summary>
    IThreadingStrategy ThreadingStrategy { get; }

    /// <summary>
    /// This object-value will be set to testContext.UserData for each created test thread.
    /// </summary>
    object InitialUserData { get; }
}
```