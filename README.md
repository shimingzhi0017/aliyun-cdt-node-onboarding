# Aliyun CDT Node Onboarding

Codex skill for configuring one Aliyun CDT ECS server: account/site and cost checks, cloud resources, Alpine installation (official cloud-init disk image or the linked tutorial's VNC path), Xray service setup, Clash Verge/Mihomo compatibility, server-level validation, and explicitly authorized resource cleanup.

## Use

Install this directory as the `aliyun-cdt-node-onboarding` skill. [`SKILL.md`](SKILL.md) is the entry point and defines the scope and authorization boundaries.

References:

- [`references/cloud-and-credentials.md`](references/cloud-and-credentials.md): account identity, China/international site detection via BSS, provisioning, shared bandwidth scope and billing/CDT attribution, image-import role and API details, cost checks, and secret handling.
- [`references/community-iso-workflow.md`](references/community-iso-workflow.md): the community tutorial's ISO/VNC sequence and optional post-install OSS/image/snapshot cleanup, including configured-system snapshots and orphan import snapshots.
- [`references/alpine-and-xray.md`](references/alpine-and-xray.md): cloud-init and ISO installation routes, Alpine operations, Xray setup, Clash Verge/Mihomo version compatibility, boot diagnostics, and server validation.

## Scope

This skill covers an individual server only. Automated traffic protection, node registration, start/stop scheduling, rotation, controller integration, and the tutorial's later keep-alive-server automation are out of scope.

Creating billable resources, formatting disks, and deleting OSS objects, images, or snapshots require explicit authorization. Never put AccessKey values, private keys, signed OSS URLs, Xray private keys, or passwords in source, logs, chat, or ordinary notes.
