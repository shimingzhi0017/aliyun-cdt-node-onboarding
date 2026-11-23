# Aliyun CDT Node Onboarding

Codex skill for configuring one Aliyun CDT ECS server: cloud resources, Alpine installation (including the linked tutorial's detailed VNC path), Xray service setup, Clash Verge/Mihomo compatibility, server-level validation, and explicitly authorized resource cleanup.

## Use

Install this directory as the `aliyun-cdt-node-onboarding` skill. [`SKILL.md`](SKILL.md) is the entry point and defines the scope and authorization boundaries.

References:

- [`references/cloud-and-credentials.md`](references/cloud-and-credentials.md): account identity, provisioning, cost checks, and secret handling.
- [`references/community-iso-workflow.md`](references/community-iso-workflow.md): the community tutorial's ISO/VNC sequence and optional post-install OSS/image/snapshot cleanup.
- [`references/alpine-and-xray.md`](references/alpine-and-xray.md): Alpine operations, Xray setup, Clash Verge/Mihomo version compatibility, and server validation.

## Scope

This skill covers an individual server only. Automated traffic protection, node registration, start/stop scheduling, rotation, controller integration, and the tutorial's later keep-alive-server automation are out of scope.

Creating billable resources, formatting disks, and deleting OSS objects, images, or snapshots require explicit authorization. Never put AccessKey values, private keys, signed OSS URLs, Xray private keys, or passwords in source, logs, chat, or ordinary notes.
