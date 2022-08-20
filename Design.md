## Database model

![rekono-model](https://user-images.githubusercontent.com/69458381/185739856-baa37014-c6d8-473e-bb1d-8e6f6791be34.png)


## Architecture diagram

![new-architecture](https://user-images.githubusercontent.com/69458381/185739880-cbe9878b-f810-4994-95ba-9be6302387d3.png)

From the left to the right, the Rekono architecture has:

1. Clients: web UI, [Rekono CLI](https://github.com/pablosnt/rekono-cli) and Telegram.
2. Backend: composed by the API REST, the Telegram Bot, the Rekono services and the database.
3. RQ queues: there are three queues in charged of hacking tool executions: 
    - Tasks queue receives the execution requests, processes it and creates the executions needed.
    - Executions queue process the tool executions. Configures the tool with the appropriated arguments, executes it and parses its results.
    - Findings queue process the findings obtained from each execution: sends user notifications, imports findings in [Defect-Dojo](https://github.com/DefectDojo/django-DefectDojo) and gets more information about vulnerabilities using the [NVD NIST](https://nvd.nist.gov) API. 