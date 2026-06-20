# k8s-learning-labs

This repository is my personal playground for learning and practicing Kubernetes and related cloud-native technologies.

> Purpose: personal learning, experiments, and labs. Not intended for production use.

## What you'll find here

- Hands-on lab exercises and configuration examples (manifests, Helm charts, Kustomize overlays).
- Notes and small scripts used while experimenting.
- Demos for common Kubernetes objects (Deployments, Services, Ingress, ConfigMaps, Secrets, RBAC, etc.).

## How I use this repo

1. Create a new folder for each lab or exercise, named with a short descriptive title and date if desired (for example: `01-nginx-deployment/`).
2. Store Kubernetes YAML manifests, Helm charts, or scripts inside the lab folder.
3. Keep short README files inside each lab folder with steps to reproduce the exercise.

## Tips & conventions

- Keep each lab self-contained so it can be applied and cleaned up independently.
- Prefer declarative manifests and include a `cleanup` section or `make` target when useful.
- Tag experimental commits with `experiment:` in the commit message.

## License & contributions

This is a personal learning repository. If you find something useful and want to suggest improvements, feel free to open an issue or a pull request. Use your discretion — content here may be incomplete or intentionally simplified for learning.

## Contact

Owner: @cesararvi

---

Happy learning!