# Protocols

## SBE
It is possible to add fields to messages, but we have to make sure to follow the guide https://github.com/real-logic/simple-binary-encoding/wiki/Message-Versioning and check manually on every PR as there are not automatic checks.

## Protobuf
- Adding new messages and RPC methods is okay
- Updating a message follow the guide: https://developers.google.com/protocol-buffers/docs/proto3#updating
- RPC methods cannot be changed
- We have a maven plugin in place which will check the compatibility of changes to the protocol and fail in case incompatible changes are done

## Message Pack
Message Pack does not have a schema, so unknown fields will be ignored. New fields should always have a default value. The code has to be written in a way that it can handle non existing fields. Fields used by old code cannot be removed and have to be set to correct values.

## Elasticsearch Index Template
As we strict typing in our Elasticsearch templates we cannot add new fields to the indices. If a change is required we have to enforce a new index with an updated template in Elasticsearch. This will prevent a rolling upgrade and probably requires user interaction.

**Note**: As we now directly export our record implementation, instead of having another abstraction, we cannot change the record values fields if we do not exclude them from the `toJson` conversion.