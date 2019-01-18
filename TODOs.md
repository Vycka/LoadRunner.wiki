_...not much time to work on this one, but it's not dead..._

## v0.8 - Architecture overhaul - This is taking longer than expected, but it has to complete soon.
* Give as much as possible fundamental control to strategy interfaces like IThreadingStrategy, ISpeedStrateg, etc... **[DONE]**
  *  Unlocks more customization without requiring changes to core.
* Decouple threads. **[DONE]**
  * No more root thread to coordinate children.
  * Better multi-threaded scalability.
* Write code with having unit tests(in the future) in mind. **[DONE]** 
* Easier settings builder. **[DONE]** 
* ReplayLogs strategy. **[DONE]** 
* Execute step error count in ITestState for limits **[DOLNE]**
* Replace async aggregator with Queue-Switching based pipeline to remove main bottleneck in the core. **[DONE]**
* Solve Scheduler issues before locking in v0.8 **[DONE]**
* Examples on how to use LoadRunner with new architecture. [IN PROGRESS]

## 0.8.X
* Create a template-project to have example structure for keeping test scenarios in manageable way with ability to invoke desired scenarios from CLI.
* Replace LoadRunnerUi WinForms with Eto.Forms
* Move to .NET Core
  * Or at least build with .NET Standard
* Unit-Tests.
* HistogramAggregator precision overhaul.
## 0.9 - TBD
Potential milestones:
* All xml-doc'ed.
* Wiki documentation.
* Cool data-flow architectural diagram.
## 1.0
* Enforcing some versioning rules [Major.Minor.Build].
* JsonStreamAggregator finalized.
  * Beta already accessible in Tools nuget.
* UI.
  * Minimalistic and ~~ugly~~ business value first Ui exists in Tools nuget.

## X.X
* GenericStrategy RnD
* Horizontal scalability.
  * RND...
  * NetworkTimer : ITimer
  * NetworkThreadPool : IThreadPool
    * ThreadPool client.
  * NetworkAggregator : IAggregator
  * HighLoadStrategy : IStrategy