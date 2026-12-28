These are OCaml libraries for web APIs. Each SDK is generated from the
API's own description, such as an OpenAPI specification, a GraphQL
schema or Google's Discovery documents. It covers the whole API, with
its documentation, and can be regenerated when the description changes.

The generated code does no I/O itself. A function returns the request
it stands for, and a **runner** sends it, with Lwt, Eio or Async. The
runner retries failed requests and paces them as each API asks. With
Lwt, the same code also runs in JavaScript and WebAssembly, in a browser,
in Node.js or in a Cloudflare Worker.

## SDKs

| Service | Repository | What it covers |
|---|---|---|
| Anthropic | [anthropic](https://github.com/ocaml-sdks/anthropic) | The Claude API, with streamed messages |
| Cloudflare | [cloudflare](https://github.com/ocaml-sdks/cloudflare) | The REST API, and Cloudflare Workers written in OCaml |
| DigitalOcean | [digitalocean](https://github.com/ocaml-sdks/digitalocean) | The API: Droplets, Kubernetes, databases, apps, the GenAI platform and the rest, and its actions |
| Discord | [discord](https://github.com/ocaml-sdks/discord) | The HTTP API for bots and applications, the Gateway's events over WebSocket, and interactions with their signatures checked |
| GitHub | [github](https://github.com/ocaml-sdks/github) | The REST API, typed GraphQL queries, webhooks and GitHub Apps |
| Google Cloud | [gcloud](https://github.com/ocaml-sdks/gcloud) | Google's REST APIs, gRPC, and layers for Cloud Storage, Pub/Sub, BigQuery and others |
| Hetzner | [hetzner](https://github.com/ocaml-sdks/hetzner) | The Cloud API and the Hetzner API |
| Kubernetes | [kubernetes](https://github.com/ocaml-sdks/kubernetes) | The stable API groups, clusters from kubeconfig files or a pod's service account, and watches |
| Linear | [linear](https://github.com/ocaml-sdks/linear) | Typed GraphQL queries for issues, projects and the rest, file uploads, OAuth apps and webhooks |
| OpenAI | [openai](https://github.com/ocaml-sdks/openai) | The OpenAI API, with streamed answers and the WebSocket APIs |
| Resend | [resend](https://github.com/ocaml-sdks/resend) | The email API: sending, domains, contacts, broadcasts and inboxes, and typed webhooks |
| Shopify | [shopify](https://github.com/ocaml-sdks/shopify) | Typed GraphQL queries for the Admin and Storefront APIs, bulk queries and webhooks |
| Stripe | [stripe](https://github.com/ocaml-sdks/stripe) | The API, v1 and v2, and typed webhooks |

## Generators and libraries

- [openapi-gen](https://github.com/ocaml-sdks/openapi-gen) generates
  bindings from an OpenAPI specification, and holds the runtime and the
  runners that all the SDKs share. It works with any specification, for
  an API that has no SDK here.
- [graphql-gen](https://github.com/ocaml-sdks/graphql-gen) gives typed
  GraphQL queries, from an API's schema.
- [navette](https://github.com/ocaml-sdks/navette) is HTTP for OCaml:
  a client, httpc, and a server, httpd, both with HTTP/1.1 and HTTP/2
  and with Lwt, Eio or Async, and the packages around them: sessions, a
  router, WebSockets. openapi-gen's native runners send the SDKs'
  requests through httpc.
- [protojson-jsont](https://github.com/ocaml-sdks/protojson-jsont) has
  [jsont](https://erratique.ch/software/jsont) codecs for the JSON form
  of protocol buffers.

[examples](https://github.com/ocaml-sdks/examples) shows several SDKs
used together. So far, it holds a GitHub App that runs as a Cloudflare
Worker.

## Status

None of these is in opam yet. openapi-gen, which the others build on,
comes first. Until then, they install from GitHub with `opam pin`, and
the READMEs of the SDKs and of the generators give the commands.
