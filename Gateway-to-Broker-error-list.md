# Gateway to Broker error list

Every request may return the following error on broker exceptions:

- REQUEST_PROCESSING_FAILURE: on exception, containing the exception message

## Control Message Errors

- ListWorkflows:
  - PARTITION_NOT_FOUND: "Workflow request must address the leader of the first partition \<PARTITION ID\>"
- GetWorkflow:
  - PARTITION_NOT_FOUND: "Workflow request must address the leader of the first partition \<PARTITION ID\>"
  - NOT_FOUND:
    - "No workflow found with BPMN process id '\<BPMN PROCESS ID\>'"
    - "No workflow found with BPMN process id '\<BPMN PROCESS ID\>' and version '\<VERSION\>'"
- Topology:

## Executable Command Errors

Every client command can be rejected due to application logic, or rejected as an "error" (i.e. the command cannot be processed).

All of the following errors can be returned by sending a command to the broker:

- PARTITION_NOT_FOUND: "Cannot execute command. Partition with id '\<ID\>' not found"
- MESSAGE_NOT_SUPPORTED: "Cannot execute command. Invalid event type '\<ValueType#name()\>'."
- INVALID_MESSAGE: "Cannot deserialize command: '\<Throwable#getMessage()\>'.
- INVALID_CLIENT_VERSION: "Client has newer version than broker (\<CLIENT VERSION\> > \<PROTOCOL VERSION\>)"
- MESSAGE_NOT_SUPPORTED: "Cannot handle message. Template id '\<SBE TEMPLATE ID\>' is not supported."

## Command Rejections

- Deployment.CREATE:
  - NOT_APPLICABLE: "Deployment already exist"
- Incident.RESOLVE:
  - NOT_APPLICABLE: "Expected to resolve an incident with key \<INCIDENT KEY\>, but no incident found."
- JobBatch.ACTIVATE:
  - BAD_VALUE: "Job batch amount must be greater than zero, got \<AMOUNT\>"
  - BAD_VALUE: "Job batch timeout must be greater than zero, got \<TIMEOUT\>"
  - BAD_VALUE: "Job batch type must not be empty"
  - BAD_VALUE: "Job batch worker must not be empty"
- Job.COMPLETE:
  - NOT_APPLICABLE: "Job is failed and must be resolved first"
  - NOT_APPLICABLE: "Job does not exist"
- Job.FAIL:
  - NOT_APPLICABLE: "Job is not currently activated"
- Job.UPDATE_RETRIES:
  - NOT_APPLICABLE: "Expected to find job with key \<KEY\>, but no job with given key exist."
  - BAD_VALUE: "Job retries must be positive"
- Message.PUBLISH:
  - BAD_VALUE: "message with id '\<ID\>' is already published"
- WorkflowInstance.CREATE:
  - NOT_APPLICABLE: "Can't manually instantiate workflow with start events of types other than none"
  - BAD_VALUE: "Workflow is not deployed"
- WorkflowInstance.CANCEL:
  - NOT_APPLICABLE: "Expected to find a workflow instance with key \<KEY\> to cancel, but found a child element instance which cannot be canceled."
  - NOT_APPLICABLE:"Expected to find a running workflow instance with key \<KEY\>, but found no workflow instance."
- WorkflowInstance.UPDATE_PAYLOAD:
  - NOT_APPLICABLE: "Workflow instance is not running"