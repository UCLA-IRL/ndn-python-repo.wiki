### Introduction

NDN-Repo is an implementation of a Named Data Networking data repository (Repo),  and follows the [Repo protocol](https://redmine.named-data.net/projects/repo-ng/wiki/Repo_Protocol_Specification). NDN-Repo is based on the [PyNDN](https://github.com/named-data/PyNDN2) library.

### NDN-Repo Server

#### Commands Interests and Response Parameter Format

NDN-Repo interacts with clients using [command Interests](https://redmine.named-data.net/projects/nfd/wiki/Command_Interests). NDN-Repo's command interests contains parameters as a ProtoBuf object:

```protobuf
message RepoCommandParameterMessage {
  message Name {
    repeated bytes component = 8;
  }
  message RepoCommandParameter {
    optional Name name = 7;
    optional uint64 start_block_id = 204;
    optional uint64 end_block_id = 205;
    optional uint64 process_id = 206;
  }
  required RepoCommandParameter repo_command_parameter = 201;
}
```

Repo's command response contains parameters as a ProtoBuf object in as the content of the Data packet:

```protobuf
message RepoCommandResponseMessage {
    message RepoCommandResponse {
        optional uint64 process_id = 206;
        optional uint64 status_code = 208;
        optional uint64 start_block_id = 204;
        optional uint64 end_block_id = 205;
        optional uint64 insert_num = 209;
        optional uint64 delete_num = 210;
    }
    required RepoCommandResponse repo_command_response = 207;
}
```

Repo's returned status code have the following definitions:

```
100: The command is OK
200: All the data have been inserted/deleted
300: The insertion/deletion command is in progress
401: The insertion/deletion command is invalidated
403: Malformed Command
404: No such insertion/deletion is in progress
```

#### Command API

There are 4 types of command interest used:

* Insert Command 

  The Insert command instructs NDN-Repo to fetch Data packets. It has the following name:

  `/<repo_prefix>/insert/<RepoCommandParameter>/<timestamp>/<random-value>/<SignatureInfo>/<SignatureValue>`

  The following parameters are used in the Insert command:

  * `repo_command_parameter.name`: Data prefix to insert
  * `repo_command_parameter.start_block_id`: Fetch sequential data starting from `start_block_id`. If `start_block_id` is not present, it is set to 0
  * `repo_command_parameter.end_block_id`: Fetch sequential data until `end_block_id`. If `end_block_id` is not present, fetch continuously until number of failures exceeds a threshold

  After NDN-Repo receives an Insert command, it will send back a response carrying a status code, along with a randomly generated `process_id` which identifies this insert process.

* Insert Check Command

  The Insert Check command checks whether a previous Insert process has completed. It has the following name:

  `/<repo_prefix>/insert check/<RepoCommandParameter>/<timestamp>/<random-value>/<SignatureInfo>/<SignatureValue>`

  The following parameters are meaningful in the Insert Check command:

  * `process_id`: The insert process ID to check

  After NDN-Repo receives an Insert Check command, it will return a response carrying a status code.

* Delete Command

  The Delete command instructs NDN-Repo to delete Data packets. If has the following name:

  `/<repo_prefix>/delete/<RepoCommandParameter>/<timestamp>/<random-value>/<SignatureInfo>/<SignatureValue>`

  The following parameters are used in the Delete command:

  - `repo_command_parameter.name`: Data prefix to delete
  - `repo_command_parameter.start_block_id`: Delete sequential data starting from `start_block_id`. If `start_block_id` is not present, it is set to 0
  - `repo_command_parameter.end_block_id`: Delete sequential data until `end_block_id`. `end_block_id` is required

  After NDN-Repo receives a Delete command, it will send back a response carrying a status code, along with a randomly generated `process_id` which identifies this delete process

* Delete Check Command

  The Delete Check command checks whether a previous Delete process has completed. It has the following name:

  `/<repo_prefix>/delete check/<RepoCommandParameter>/<timestamp>/<random-value>/<SignatureInfo>/<SignatureValue>`

  The following parameters are meaningful in the Delete Check command:

  - `process_id`: The delete process ID to check

  After NDN-Repo receives an Delete Check command, it will return a response carrying a status code.

#### Data Fetching

Clients can fetch Data packets stored in NDN-Repo using ordinary Interests.

#### TCP Bulk Insertion Protocol

NDN-Repo listens on port 6367. Clients can establish a TCP connection, and transfer multiple Data packets over this connection.

### Example Clients