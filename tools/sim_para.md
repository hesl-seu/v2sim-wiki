# Multi-process parallel simulation tool

`v2sim-para` is a GUI tool for parallel simulation.

![alt text](../imgs/10.png)

Click `Load...` to add a case. After you open a case, you will see the configuration dialog (the left one). A group of cases will be created according to the sample case, with difference in certain parameter.

`Other params` is the command parameters shared by the added cases.

`Item` is the parameter that differs. Such item must be an integer, ranging from `Start` to `End` with given `Step`. Note that `Start` is included while `End` is excluded. For example, when `Start = 5, End = 21, Step = 1`, the parameter will be set as every integer from 5 to 20, just the Python's slice `range(5, 21, 1)`.

`Statistics` is the data to be recorded. It is also shared by all the added cases.

After adding case, you can click the button `Run!` to start the simulation. The progress is shown in the last column. When all cases are done, you can close the window safely.