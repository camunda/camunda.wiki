# Error Guidelines

## Messages

Error messages should **always** be meaningful: a message should help users (who may or may not be Zeebe developers) to understand what happened, and hint at what steps should be taken next. Whenever possible, it should be sufficient for users to **understand** and **fix** the error themselves. 

At the same time, messages should not be too long and overly detailed; if it is not possible to succinctly explain the what happened and how to fix it, additional information can be provided through metadata.

Error metadata can be passed to gRPC errors as trailing metadata (see `com.google.Status`) or for normal Java exceptions as exception properties.

> TODO: reorganise

Every error message should clearly express what was the expected state, what was the actual invalid state, and contain any relevant context information, e.g. `Expected [EXPECTED], but got [ACTUAL] in [CONTEXT]`.

> When rethrowing checked errors as runtime errors for which we did not write the message, we should still expect that it may end up being returned to the client. We should then write a clear error message which conforms to our general guidelines, and add the original exception as the cause. For example, if rethrowing a `RocksDBException`, we could write `Expected to put <VALUE> to <KEY> in DB, but operation failed.`, with the exception as cause.

## Client errors

The following is a set of guidelines when generating errors that can be reported, either directly (e.g. command rejections) or indirectly (e.g. an uncaught exception during control message processing which is propagated to the client).

### Error types

Two error types may be returned to the client: broker errors, and command rejections.

#### Rejections

Command rejections should be returned only when the client tried to execute a command, and the command was syntactically valid, but could not be processed. For example:

- one or more invalid arguments (e.g. integer should be positive but was negative)
- a required entity does not exist (e.g. complete a non existing job)
- attempting to create an entity which already exists (e.g. publish a message with an ID that was already published)
- expected a required entity to be in a certain state but it is not (e.g. create workflow instance on a workflow which has message start event)

Command rejections **should not** be returned for exceptional errors (e.g. `NullPointerException`) or errors not directly related to the command entity (e.g. command is `DeployWorkflow` but the deploy partition is not found).

Command rejections are returned by writing the record back with its `recordType` set to `RecordType.COMMAND_REJECTION` and filling out the `rejectionReason` property. Messages should conform to the [general error messages guidelines](#messages).

> TODO: rewrite examples

For example, when trying to create a workflow instance for a non existing workflow:

> Expected to create instance of workflow 4 but no such workflow exists.

If applicable (and not immediately obvious), you should also include steps on how to fix the error after the reason.

For example, if a client tries to complete a failed job:

> Expected job 1 to be activated but it is marked as failed. Resolve the incident before attempting again.

#### Broker Errors (to be renamed?)

Broker errors should be returned for any error that is not a command rejection. For example, Alice tries to publish a message to partition 4, which does not exist (for whatever reason). The broker will return an error that the partition does not exist, but this was not directly related to the command processing, as the command (`PublishMessage`) was never actually processed.

Broker errors are returned by writing by an `ErrorResponse` back to the client. Messages should conform to the [general error messages guidelines](#messages).

> TODO: add examples

> Failed to publish message: target partition calculated as 4 from correlation key, but no such partition found.