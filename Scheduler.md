> [!NOTE]
> Ether’s internal docs are still under development; expect changes to be made to reflect new codebase changes.

> [!WARNING]
> **Before reading:** this page is __HIGHLY__ volatile as this continues to be actively refactored.

The scheduler, currently named the WorkQueue, allows for tasks to be scheduled on the main thread on the next tick. The goal of this system is to allow for tasks to encapsulate smaller subtasks that ultimately count as a single piece of work. The tasks themselves can be sync or async. Once all of the subtasks are completed, a callback can be run to finalize any additional work. Once the entire task is complete, additional callbacks can be run to, for example, indicate to a player that the task has completed successfully, or handle the final status.