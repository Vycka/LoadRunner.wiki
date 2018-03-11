_...not much time to work on this one, but it's not dead..._

## v0.8 - Architecture overhaul ~2018 Q1

* Give as much as possible fundamental control to strategy interfaces like IThreadingStrategy, ISpeedStrateg, etc... **[DONE]**
  *  Unlocks more customization without requiring changes to core.
* Decouple threads. **[DONE]**
  * No more root thread to coordinate children.
  * Better multi-threaded scalability.
* Write code with having unit tests(in the future) in mind. **[DONE]** 
* Easier settings builder. **[DONE]** 
* ReplayLogs strategy. **[DONE]** 
* Examples on how to use LoadRunner with new architecture. [IN PROGRESS]

## 0.8.X
* Move to .NET Core
* Replace LoadRunnerUi WinForms with Eto.Forms
## 0.9 - TBD
Potential milestones:
* All xml-doc'ed.
* Wiki documentation.
* Cool data-flow architectural diagram.
* Unit-Tests.
* HistogramAggregator precision overhaul.
* Examples.
## 1.0
* Enforcing some versioning rules [Major.Minor.Build].
* JsonStreamAggregator finalized.
  * Beta already accessible in Tools nuget.
* UI.
  * Minimalistic and ~~ugly~~ business value first Ui exists in Tools nuget.

## X.X
* GenericStrategy RnD
* Execute step error count in ITestState for limits
* Horizontal scalability.
  * RND...
  * NetworkTimer : ITimer
  * NetworkThreadPool : IThreadPool
    * ThreadPool client.
  * NetworkAggregator : IAggregator
  * HighLoadStrategy : IStrategy