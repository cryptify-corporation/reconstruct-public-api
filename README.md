# Reconstruct Public API

The client contract of the [Reconstruct](https://reconstruct.dev) Public API: find published products, describe them and get their code, design tokens, editable designs and media from your own programs. The same operations are available over gRPC and REST.

| | |
| --- | --- |
| Contract | [`proto/public_api/v1/public_api.proto`](proto/public_api/v1/public_api.proto) |
| Service | `reconstruct.public_api.v1.PublicApiService` |
| REST base URL | `https://reconstruct.dev/api/v1` |
| Documentation | [Connect via API](https://reconstruct.dev/docs/connect-api), [REST](https://reconstruct.dev/docs/api/rest), [gRPC](https://reconstruct.dev/docs/api/grpc) |

## Authorization

Create a token with the **API** scope as described in [Connect via API](https://reconstruct.dev/docs/connect-api) and send it with every call as `Authorization: Bearer <token>`.

## REST

```sh
curl -fsS "https://reconstruct.dev/api/v1/products?limit=10" \
  -H "Authorization: Bearer ${CR_RECONSTRUCT_API_TOKEN}"
```

## gRPC

The contract has no imports, so one file is enough to generate a client:

```sh
protoc -I proto --python_out=. proto/public_api/v1/public_api.proto
```

The documentation has complete examples for [Python](https://reconstruct.dev/docs/api/grpc/python), [C#](https://reconstruct.dev/docs/api/grpc/csharp), [TypeScript](https://reconstruct.dev/docs/api/grpc/typescript), [Go](https://reconstruct.dev/docs/api/grpc/go), [Rust](https://reconstruct.dev/docs/api/grpc/rust), [Java](https://reconstruct.dev/docs/api/grpc/java) and [C++](https://reconstruct.dev/docs/api/grpc/cpp), and the address of the gRPC endpoint.

## Limits and support

New code and design results use your monthly allowance; see the [terms](https://reconstruct.dev/terms) and the [privacy policy](https://reconstruct.dev/privacy). For questions use [reconstruct.dev/support](https://reconstruct.dev/support) or open an issue in this repository.

## License

See [LICENSE](LICENSE).
