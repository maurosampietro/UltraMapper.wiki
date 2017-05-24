The work of a mapper is divided into two steps: initialization and execution.
While the initialization step is performed only once, the generated code is executed many times.

Of course, mappers will try to generate the minimal code needed to achieve the result.
Lesser the code, better the performance.

But is the best mapper the one who performed the execution step faster? Not really.

A mapper able to handle complex scenarios will have a more complex, and thus slower, initialization step.
The more are the features a mapper provides, the slower its initialization step will be.

The initialization step is so complex that the amount of time spent into this step will not be negligible even running the generated code millions of times.

Clearly, the best mapper is the one who executed the whole job (init+exec) in the shortest time.
So it does make sense to benchmark not only the execution step, but the whole task.

Moreover, tipically, mappers are implemented by strongly divididing their job into an initialization/registration step
and the execution step, but UltraMapper does, since it generates the mappings 'on demand' as soon as they are needed.