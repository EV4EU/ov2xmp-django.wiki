## Overview of task management pipeline for OCPP requests

In summary, in order for someone to initiate a synchronous request to the O-V2X-MP for an underlying EVCS (i.e., if `sync` is set to `true`):

<img width="564" height="459" alt="image" src="https://github.com/user-attachments/assets/21f4acfe-50c3-431e-bfc9-ce8f198867d1" />

```plantuml
@startuml
actor user as "User app"
participant ov2xmp as "OV2XMP \nREST API"
entity celery as "Celery Task"
participant csms as "CSMS \nREST API"
entity cp as "ChargePoint\n (mobilityhouse)"

user -> ov2xmp : REST API request
activate user
ov2xmp -> celery : Call task \nfunction
celery -> csms : REST API call
csms -> cp : Call method
cp -> csms : Call resonse
csms -> celery : REST API \nresponse
celery -> ov2xmp : Call response
ov2xmp -> user : REST API \nresponse
deactivate user
@enduml
```

In case of an asynchronous request (i.e., if `sync` is set to the default value (`false`):

<img width="635" height="603" alt="image" src="https://github.com/user-attachments/assets/870b0a37-2689-4bf4-99aa-340cd5fdc684" />

```plantuml
@startuml
actor user as "User app"
participant ov2xmp as "OV2XMP \nREST API"
entity celery as "Celery Task"
participant csms as "CSMS \nREST API"
entity cp as "ChargePoint\n (mobilityhouse)"

user -> ov2xmp : REST API call
activate user
ov2xmp -> celery : submit task
celery -> ov2xmp : task ID
activate celery
ov2xmp -> user : task ID
deactivate user
celery -> csms : REST API call
csms -> cp : Call method
cp -> csms : Call resonse
csms -> celery : REST API \nresponse
celery -> celery : Update task \nstatus
user -> ov2xmp : Request task status
activate user
ov2xmp -> celery : Request task status
celery -> ov2xmp : Task status
ov2xmp -> user : Task status
deactivate user
@enduml
```

