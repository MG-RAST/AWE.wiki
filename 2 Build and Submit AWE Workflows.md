## 1. Build AWE workflow and submit jobs

### 1.1 Build workflow template

To submit a job, we need specify workflow template and input data. 

Here is a sample workflow template:

https://github.com/MG-RAST/AWE/blob/master/templates/pipeline_templates/simple_example.template

Following link give a detailed description on workflow document specification:

https://github.com/MG-RAST/AWE/wiki/Workflow-Document-Specification

### 1.2 Submit a job

Job is submitted via REST API (POST). For user convenience, we provide a perl script to wrap the API. The script is available at:

https://github.com/MG-RAST/AWE/blob/master/utils/awe_submit.pl

Usage:

<code>awe_submit.pl ­-awe=localhost:8001 ­-shock=localhost:8000 ­-upload=benchmark.fna ­-pipeline=simple_example.template ­-token="your_kbase_oauth_token"</code>

detailed use case description can be found inside the script.

