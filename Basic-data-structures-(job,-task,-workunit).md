# Job

| Attribute     | Type     | Json string | Values | Notes    |
| ------------- | -------- | ----------- | ------ | -------- |
| **Id**       | string | id | e.g. c779a7f7-953d-4079-8388-591ee2065bad | uuid |
| **Jid**      | string | jid | e.g. 12367 | incremental job id  per awe-server domain |
| **Info** | \*Info      |   info |   | job info |
| **Tasks** | []\*Task   |   tasks |   |an array of task struct |
| **State** | string     |   state | **init**: initial state at job submission<br />**queued**:parsed and waiting in queue<br />**in-progress**:at least one workunit is out<br />**completed**: all tasks done<br />**suspend**: paused for failure or manually<br />**deleted**: manually removed||
| **Registered** | bool     |   registered |**true**: in the queue (in memory) <br />**false**: in mongodb only  |  |
| **RemainTasks** | int      |   remaintasks |0 -- len(Tasks)   | number of tasks not done |
| **UpdateTime** | time.Time      |   updatetime |e.g."2014-02-09T15:43:40.574Z"  | timestamp for last state update |
| **Notes** | string      |   notes |e.g."job suspended for xxx reason"  | notes for last state update |

