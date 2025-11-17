# HMS Ansible Deployment

This workspace contains an Ansible playbook and roles to deploy the Hospital Management System (HMS):

- Backend: built and run as a Docker container on the `backend_hosts` group.
- Frontend: built as a Docker image and deployed to Kubernetes on hosts in the `k8s_master` group.

Prerequisites
- Ansible 2.10+ with collections `community.docker` and `kubernetes.core` installed.
- Docker installed on the backend host and on the control node if building locally.
- Kubernetes cluster access (kubectl / kubeconfig) from the `k8s_master` host.

Quick usage

1. Edit `inventory.ini` and make sure `backend_hosts` and `k8s_master` point to correct hosts.
2. (Optional) export `KUBECONFIG` environment variable on the k8s master host so Ansible can apply manifests.
3. Run the playbook:

```powershell
ansible-playbook -i inventory.ini site.yml
```

Notes
- The playbook uses `community.docker` for building images and running containers and `kubernetes.core.k8s` for applying K8s manifests.
- Adjust ports, image names and registry/push logic in role defaults before running in production.
