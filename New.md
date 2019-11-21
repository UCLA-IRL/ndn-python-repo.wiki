# NDN Repo Wiki

### Introduction

NDN-Repo is an implementation of Named Data Networking (NDN) data repository (Repo), and follows the [Repo protocol](https://redmine.named-data.net/projects/repo-ng/wiki/Repo_Protocol_Specification). NDN-Repo is based on the [python-ndn](https://github.com/zjkmxy/python-ndn) library.

* [NDN-Repo Clients](https://github.com/JonnyKong/NDN-Repo/wiki/Client)

* NDN-Repo Server
* Command Interest and Response Format

### NDN-Repo Server

NDN-Repo server daemon can be starter with systemd.

### Commands Interest and Response Format

NDN-Repo interacts with clients using command interests. NDN-Repo's command interests follow the Repo protocol spec, and it's serialized using python-ndn's [TLVModel](https://python-ndn.readthedocs.io/en/latest/src/examples/tlv_model.html). Fields are encoded in order:

1) Command Parameter

```python
class RepoCommandParameter(TlvModel):
    name = NameField()
    start_block_id = UintField(RepoTypeNumber.START_BLOCK_ID)
    end_block_id = UintField(RepoTypeNumber.END_BLOCK_ID)
    process_id = UintField(RepoTypeNumber.PROCESS_ID)
```

2) Command Response

```python
class RepoCommandResponse(TlvModel):
    name = NameField()
    start_block_id = UintField(RepoTypeNumber.START_BLOCK_ID)
    end_block_id = UintField(RepoTypeNumber.END_BLOCK_ID)
    process_id = UintField(RepoTypeNumber.PROCESS_ID)
    status_code = UintField(RepoTypeNumber.STATUS_CODE)
    insert_num = UintField(RepoTypeNumber.INSERT_NUM)
    delete_num = UintField(RepoTypeNumber.DELETE_NUM)
```

