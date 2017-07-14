_...not much time to work on this one, but it's not dead..._

## v0.8 - Architecture overhaul
* Give as much as possible fundamental control to strategy interfaces like IThreadingStrategy, ISpeedStrateg, etc...
  *  Unlocks more customization without requiring changes to core.
* Decouple threads. 
  * No more root thread to coordinate children.
  * Better multi-threaded scalability.
* Easier settings builder.
## 0.9 - TBD
Potential milestones:
* All xml-doc'ed.
* Wiki documentation.
* Cool data-flow architectural diagram.
* Unit-Tests.
* HistogramAggregator precision overhaul.
* Examples.
* ReplayLogs execution configuration preset.
## 1.0
* Enforcing some versioning rules [Major.Minor.Build].
  * Minimalistic and ~~ugly~~ business value first Ui exists in Tools nuget.
* JsonStreamAggregator finalized.
  * Beta already accessible in Tools nuget.
* Horizontal scalability.
* UI.