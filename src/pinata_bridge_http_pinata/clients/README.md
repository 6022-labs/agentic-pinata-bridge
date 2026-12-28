# pinata_bridge_http_pinata clients

`oapi_client.gen.go` is the generated HTTP transport this adapter uses to reach Pinata.
It is produced by `oapi-codegen` (pinned `v2.5.1`) from `pinata-api-v3.yaml`, Pinata's
own OpenAPI spec — vendored here so generation never depends on `docs.pinata.cloud`.

`oapi_codegen.yaml` restricts generation to the two operations this service consumes
(`pinByCid`, `listFiles`). The full spec does not generate: `/groups/{network}` declares
a positional path parameter it never defines, which `oapi-codegen` rejects.

Do not edit `oapi_client.gen.go` by hand. To regenerate:

```sh
sh src/pinata_bridge_http_pinata/clients/generate_client.sh                 # from the vendored spec
sh src/pinata_bridge_http_pinata/clients/generate_client.sh --refresh-spec  # pull upstream first
```

Then refresh the mocks with `make mocks`.

`../services/pinata_requester.go` wraps the generated `ClientWithResponses` and maps
Pinata's wire shapes to the `PinataRequesterInterface` port the domain depends on.
