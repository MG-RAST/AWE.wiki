# JobPerf

| Attribute     | Type     | Json string |  Notes    |
| ------------- | -------- | ----------- | ------  |
| **Id**       | string | job id |  |  
| **Queued**      | int64 | queued | unix time stamp when job created |
| **Start**      | int64 | start | unix time stamp when job started (first workunit checked out) |
| **End**      | int64 | end | unix time stamp when job completed (last workunit done) |
| **Resp**      | int64 | resp | job response time (in Second) (end - queued) |
| **Ptasks**      | map[string]*TaskPerf | task_stats | detailed per task perf stats, map key is task id |
| **Pworks**      | map[string]*WorkPerf | work_stats | detailed per workunit perf stats, map key is workunit id |

# TaskPerf

| Attribute     | Type     | Json string |  Notes    |
| ------------- | -------- | ----------- | ------  |
| **Queued**      | int64 | queued | unix time stamp when task becomes ready |
| **Start**      | int64 | start | unix time stamp when task started (first workunit checked out) |
| **End**      | int64 | end | unix time stamp when task completed (last workunit done) |
| **Resp**      | int64 | resp | task response time (in Second) (end - queued) |
| **InFileSizes**  | []int64 | size_infile | an array of sizes of each input file (in Byte) |
| **OutFileSizes**  | []int64 | out_infile | an array of sizes of each out file (in Byte) |

# WorkPerf

| Attribute     | Type     | Json string |  Notes    |
| ------------- | -------- | ----------- | ------  |
| **Queued**      | int64 | queued | unix time stamp when task becomes ready |
| **Start**      | int64 | start | unix time stamp when task started (first workunit checked out) |
| **End**      | int64 | end | unix time stamp when task completed (last workunit done) |
| **Resp**      | int64 | resp | task response time (in Second) (end - queued) |
| **InFileSizes**  | []int64 | size_infile | an array of sizes of each input file (in Byte) |
| **OutFileSizes**  | []int64 | out_infile | an array of sizes of each out file (in Byte) |

# 

| Attribute     | Type     | Json string | Values | Notes    |
| ------------- | -------- | ----------- | --------- | ----- |
| **Id**       | string | id | e.g. c779a7f7-953d-4079-8388-591ee2065bad_1 | jobid_stage |
| **Info** | \*Info      |   info |   | job info (inherited) |
| **Inputs** |  IOmap      |   inputs |   | list of input files |
| **Outputs** |  IOmap      |  outputs |   | list of output files |
| **Predata** |  IOmap      |  predata |   | list of prerequisite data (e.g. reference dbs) |
| **Cmd**      | \*Command  | cmd |  | cmd definition (cmd name, args, etc) |
| **Partition** | *PartInfo   | partinfo  |   | how to split files (which files to split/merge, what index to use) |
| **MaxWorkSize** | int     | maxworksize | e.g. 50 | max input per workunit (in MB) |
| **TotalWork** | int   |  totalwork | e.g. 16   | number of workunits to split |
| **RemainWork** | int   |  remainwork | e.g. 7   | number of workunits that not done |
| **State** | string     |   state | **init**: initial state<br />**queued**:ready and waiting in queue<br />**in-progress**:at least one workunit is out<br />**pending**:not parsed yet for parent task not done<br />**completed**: all workunits done<br />**suspend**: paused for failure or manually<br />  |  |
| **CreatedDate** | time.Time      |   createdate |e.g."2014-02-09T15:43:40.574Z"  | timestamp (“queued”) |
| **StartedDate** | time.Time      |   starteddate |e.g."2014-02-09T15:45:40.574Z"  | timestamp for (“in-progress”) |
| **CompletedDate** | time.Time      |  completeddate |e.g."2014-02-09T15:46:40.574Z"  | timestamp for (“completed”) |
| **ComputeTime** | int    |  computetime  |e.g. 3600  |  aggregated  workunit compute walltime (in second) |

# Workunit

| Attribute     | Type     | Json string | Values | Notes    |
| ------------- | -------- | ----------- | ------ | -------- |
| **Id**       | string | id | e.g. c779a7f7-953d-4079-8388-591ee2065bad_1_5 | jobid_stage_rank |
| **Info** | \*Info      |   info |   | job info (inherited) |
| **Inputs** |  IOmap      |   inputs |   | inherited from task |
| **Outputs** |  IOmap      |  outputs |   |  inherited from task |
| **Predata** |  IOmap      |  predata |   | inherited from task |
| **Cmd**      | \*Command  | cmd |  | inherited from task  |
| **Rank** | int   | rank  | 0 or 5  | 0 means it is the only workunit, an integer >0 means it is one of multiple splits |
| **Partition** | *PartInfo   | partinfo  |   | inherited from task |
| **State** | string     |   state |  **queued**:waiting in queue<br />**checkout**:being checked out by some client<br />**completed**:successfully done<br />**suspend**: failed thus suspended |  |
| **Failed** | int      |  e.g. 2  | number of times failed (can result in “suspend” if larger than threshold (e.g. 5) |
| **CheckoutTime** | time.Time      |   checkout_time |e.g."2014-02-09T15:43:40.574Z"  | timestamp being checked out |
| **Client** |  string    |  client |   | id of the client which is processing this workunit |
| **ComputeTime** | int    | computetime  |e.g. 600  |  compute walltime (in second) |
