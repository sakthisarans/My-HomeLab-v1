# My-HomeLab

Short overview of this repository and how to use it.

## Repository layout

- [.gitignore](.gitignore)
- [Readme.md](Readme.md)
- ansible/
  - [ansible/ansible-initial-setup.yaml](ansible/ansible-initial-setup.yaml)
  - [ansible/ansible-restore-data.yaml](ansible/ansible-restore-data.yaml)
  - [ansible/ansible-setup-user.yaml](ansible/ansible-setup-user.yaml)
  - [ansible/hosts](ansible/hosts)
  - [ansible/vars.yml](ansible/vars.yml)
- exp/
  - [exp/new.kubeconfig](exp/new.kubeconfig)
  - immich/
    - [exp/immich/.env](exp/immich/.env)
    - [exp/immich/docker-compose.yml](exp/immich/docker-compose.yml)
    - [exp/immich/hwaccel.ml (1).yml](exp/immich/hwaccel.ml (1).yml)
    - [exp/immich/hwaccel.transcoding (1).yml](exp/immich/hwaccel.transcoding (1).yml)
    - [exp/immich/prometheus.yml](exp/immich/prometheus.yml)
    - [exp/immich/library/](exp/immich/library/)
    - [exp/immich/postgres/](exp/immich/postgres/)
  - [exp/listmonk/compose.yaml](exp/listmonk/compose.yaml)
  - n8n/
    - [exp/n8n/.env](exp/n8n/.env)
    - [exp/n8n/compose.yaml](exp/n8n/compose.yaml)
    - [exp/n8n/local-files/](exp/n8n/local-files/)
  - pihole/
    - [exp/pihole/compose.yaml](exp/pihole/compose.yaml)
    - [exp/pihole/etc-pihole/](exp/pihole/etc-pihole/)
- kube/
  - [kube/config/](kube/config/)
  - [kube/ghost.yaml](kube/ghost.yaml)
  - [kube/immich.yaml](kube/immich.yaml)
  - [kube/n8n.yaml](kube/n8n.yaml)
  - [kube/](kube/)
  - [kube/ingress/](kube/ingress/)
  - [kube/namespaces/](kube/namespaces/)
  - [kube/resources/](kube/resources/)
  - [kube/secret/](kube/secret/)
  - [kube/storage/](kube/storage/)

## Purpose

This repo contains:
- Ansible playbooks to provision and configure a MicroK8s-based home lab and related services ([ansible/ansible-initial-setup.yaml](ansible/ansible-initial-setup.yaml)).
- Kubernetes manifests for services intended to run on the cluster ([kube/](kube/)).

## Quick start (provision a MicroK8s cluster)

1. Review variables:
   - [ansible/vars.yml](ansible/vars.yml)

2. Run the initial setup playbook (example):
   - ansible-playbook -i ansible/hosts ansible/ansible-initial-setup.yaml -e @ansible/vars.yml

   Notes:
   - The initial playbook installs snapd and MicroK8s, enables addons, and prepares master/worker join tokens. See [ansible/ansible-initial-setup.yaml](ansible/ansible-initial-setup.yaml) for details.
   - Generated join tokens are produced on the master and then applied to workers by the playbook.

3. After provisioning:
   - Use the kubeconfig at [exp/new.kubeconfig](exp/new.kubeconfig) or `microk8s config` to interact with the cluster.
   - Deploy the manifests in [kube/](kube/) (for example `kubectl apply -f kube/immich.yaml`).

## Common workflows

- Add or update users: [ansible/ansible-setup-user.yaml](ansible/ansible-setup-user.yaml)
- Restore data or persistent storage: [ansible/ansible-restore-data.yaml](ansible/ansible-restore-data.yaml)
- Inspect the playbook that sets up cloudflared services and systemd units: [ansible/ansible-initial-setup.yaml](ansible/ansible-initial-setup.yaml)

## Notes & tips

- The initial playbook waits for MicroK8s readiness and enables addons like dns, storage, metallb, ingress, dashboard and metrics-server. See the addon list in [ansible/ansible-initial-setup.yaml](ansible/ansible-initial-setup.yaml).
- Cloudflared tunnel configuration and systemd service files are created by the ansible playbook. Ensure `tunnel1_id`, `tunnel2_id`, and other cloudflared-related variables are set in [ansible/vars.yml](ansible/vars.yml) before running the `cloudflared` tag.
- Use `ansible-playbook --tags microk8s,join` to focus on cluster install/join flow.

## Troubleshooting

- If MicroK8s is not ready, check the output of `microk8s status --wait-ready` on the target host(s).
- For join failures, inspect the generated join command captured by the master play and available in host vars after running the playbook. Inspect [ansible/ansible-initial-setup.yaml](ansible/ansible-initial-setup.yaml) to see how the join command is extracted.

## Contributing / Extending

- Add more Kubernetes manifests under `kube/` and apply them against the cluster.
- Add or modify Ansible tasks in `ansible/` to extend provisioning logic.

## Files referenced in README (quick links)

- [.gitignore](.gitignore)
- [Readme.md](Readme.md)
- [ansible/ansible-initial-setup.yaml](ansible/ansible-initial-setup.yaml)
- [ansible/ansible-restore-data.yaml](ansible/ansible-restore-data.yaml)
- [ansible/ansible-setup-user.yaml](ansible/ansible-setup-user.yaml)
- [ansible/hosts](ansible/hosts)
- [ansible/vars.yml](ansible/vars.yml)
- [kube/config/](kube/config/)
- [kube/ghost.yaml](kube/ghost.yaml)
- [kube/immich.yaml](kube/immich.yaml)
- [kube/n8n.yaml](kube/n8n.yaml)
- [kube/](kube/)
- [kube/ingress/](kube/ingress/)
- [kube/namespaces/](kube/namespaces/)
- [kube/resources/](kube/resources/)
- [kube/secret/](kube/secret/)
- [kube/storage/](kube/storage/)