# Clusterbase API protobuf definitions

Generate a native gRPC client for the [Sandbox API](proto/cluster/infra/v1/sandbox.proto) in your preferred language. The service supports sandbox lifecycle, command execution, file access, and port access. For a higher-level TypeScript client, use the [Clusterbase SDK](https://github.com/clusterbase/sdk-typescript).

## Generate a Python client

From a checkout of a release tag, run these commands in a Python virtual environment:

```sh
python -m pip install grpcio-tools
mkdir -p generated
python -m grpc_tools.protoc -I proto --python_out=generated --grpc_python_out=generated \
  proto/cluster/infra/v1/sandbox.proto
```

Set `CLUSTERBASE_TOKEN` to your API key. Run Python with `PYTHONPATH=generated` to use the generated client:

```python
import os
import grpc
from cluster.infra.v1 import sandbox_pb2, sandbox_pb2_grpc

with grpc.secure_channel("api.clusterbase.dev:443", grpc.ssl_channel_credentials()) as channel:
    client = sandbox_pb2_grpc.SandboxServiceStub(channel)
    response = client.ListSandboxes(
        sandbox_pb2.ListSandboxesRequest(),
        metadata=(("authorization", f"Bearer {os.environ['CLUSTERBASE_TOKEN']}"),),
        timeout=15,
    )
    for sandbox in response.sandboxes:
        print(sandbox.id)
```

Pin a release tag when generating bindings. Maintainers check schema compatibility with the previous public release using Buf.
