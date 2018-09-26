Server works in the next mode: receive two moves and step by step execute it. **By first** move platform will be turned to establish the necessary direction of movement and **by second** will travel in a straight line to the finish point.
Messages from server to client:

| Number |     Message    |                                              Comment                                             |
|:------:|:--------------:|:------------------------------------------------------------------------------------------------:|
|    1   |      done      |                            Platform successfully reached the position                            |
|    2   | invalid string |                              One of input string has invalid format                              |
|    3   |    {n} error   | Some error occurred while the platform performed the transition to the point with the number {n} |