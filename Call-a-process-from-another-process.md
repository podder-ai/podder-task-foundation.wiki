The Podder Task Foundation also allows you to call another process from a process. By doing so, you can split a process into multiple processes and call them sequentially from the process for pipeline execution.

By splitting a task into multiple processes, you can increase the reusability of each process. For information on how to copy a specific process from another repository, see [Import process from the other repositories](https://github.com/podder-ai/podder-task-foundation/wiki/Import--process-from-the-other-repositories).

## Execute a single process from another process

If just you want to run one single process, you can use `Pipeline.execute_process`.

```
from podder_task_foundation.pipeline import Pipeline

output_payload = Pipeline.execute_process("process_name", input_payload=input_payload, context=context)
```



