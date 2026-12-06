# Aliyun CDT Node Onboarding

Agent skill for configuring one Aliyun CDT ECS server: account/site and cost checks, cloud resources, Alpine installation (official cloud-init disk image or the linked tutorial's ISO/VNC path), Xray service setup, Clash Verge/Mihomo compatibility, server-level validation, recovery snapshots, and explicitly authorized resource cleanup.

## Use

Install this directory as the `aliyun-cdt-node-onboarding` skill. [`SKILL.md`](SKILL.md) is the entry point and defines the scope, authorization boundaries, and execution order.

References:

- [`references/cloud-and-credentials.md`](references/cloud-and-credentials.md): account identity, China/international site detection via BSS, cloud resource order, shared bandwidth billing modes and CDT attribution, image-import role/API prerequisites, and read-only external controller checks.
- [`references/alpine-and-xray.md`](references/alpine-and-xray.md): cloud-init and ISO installation routes, base OS and SSH hardening, Xray baseline, Clash Verge/Mihomo compatibility, OpenRC boot troubleshooting, and layered validation.
- [`references/community-iso-workflow.md`](references/community-iso-workflow.md): the community tutorial's verbatim ISO/VNC installation steps and non-copy guardrails (loaded only when using the ISO/VNC route).
- [`references/cleanup-and-recovery.md`](references/cleanup-and-recovery.md): configured-system recovery snapshots vs. import-media snapshots, site-specific free quota checks, image/snapshot/OSS cleanup order, temp-file cleanup, and the unified deployment record template.

## Scope

This skill covers an individual server only. Automated traffic protection, node registration, start/stop scheduling, rotation, controller integration, and the tutorial's later keep-alive-server automation are out of scope.

Creating billable resources, formatting disks, creating snapshots, stopping/starting ECS instances for recovery tests, and deleting OSS objects, buckets, images, or snapshots require explicit authorization. Never put AccessKey values, private keys, signed OSS URLs, Xray private keys, or passwords in source, logs, chat, or ordinary notes.
