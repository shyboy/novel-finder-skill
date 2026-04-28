# Source Route Taxonomy

Use this file when classifying how a found book can be described to the user.

## Route types

- `official_reading`
- `official_free_content`
- `authorized_download`
- `public_domain`
- `user_owned_file`
- `user_provided_allowed_url`
- `partial_preview`
- `unavailable`
- `unsupported_restricted`

## Core-skill behavior

- `official_reading`: return the official entry URL
- `official_free_content`: note that the route may become processable in a future private extension
- `authorized_download`: note that the route may become processable in a future private extension
- `public_domain`: note that the route may become processable in a future private extension
- `user_owned_file`: mention that local import is a future private-extension path
- `user_provided_allowed_url`: mention that processing user-provided allowed URLs is a future private-extension path
- `partial_preview`: label as preview-only
- `unavailable`: say no usable route was confirmed
- `unsupported_restricted`: explain that the route appears restricted or unsuitable for automatic handling

## Hard rule

Do not describe preview-only, restricted, or unavailable routes as full acquisition.
