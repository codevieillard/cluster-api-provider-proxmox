# Fork note

Branch `fix/go-proxmox-v0.12.0`: upstream CAPMOX v0.9.2 with go-proxmox bumped from v0.8.2 to
v0.12.0, nothing else. Proxmox VE 9.2.31+ reports a used VM ID as "guest ID N is already in use";
go-proxmox v0.8.2 only recognises "VM N already exists", so CAPMOX cannot pick VM IDs from a
`vmIDRange` or delete VMs. See upstream issue #972.

Images: `ghcr.io/codevieillard/cluster-api-provider-proxmox:<tag>`, built by the upstream
container-image workflow on `v*` tags. Other workflows are removed on this branch.
Tests in `pkg/proxmox/goproxmox` still assert error strings of the old library.

Retire this fork once an upstream release ships go-proxmox >= v0.12.0.
