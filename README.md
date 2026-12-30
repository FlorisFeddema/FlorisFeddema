<a href="https://www.cncf.io/training/kubestronaut/"><img align="right" src="assets/golden-kubestronaut.svg" alt="Golden Kubestronaut" width="140" /></a>

# Hi, I'm Floris Feddema 👋

**Kubernetes & Platform Engineer** at [Info Support B.V.](https://www.infosupport.com), based in Roermond, The Netherlands.
I build and run cloud native platforms, write Go, and spend way too much time on my homelab.

- ☸️ **Kubernetes** is my daily driver: GitOps, operators, observability and storage
- 🐹 **Go** is my language of choice for tooling, exporters and operators
- ☁️ Cloud native in general: if it's in the CNCF landscape, I've probably tried it
- 🚀 [**Golden Kubestronaut**](https://www.cncf.io/training/kubestronaut/): I hold every CNCF certification plus the LFCS, and I'm the first Golden Kubestronaut in Limburg
- 🔭 Currently building [operatarr](https://github.com/FlorisFeddema/operatarr) and [extended-ceph-exporter](https://github.com/FlorisFeddema/extended-ceph-exporter)
- 🔁 Always tinkering on my [homelab](https://github.com/FlorisFeddema/homelab) and the [k8s-at-our-homes](https://github.com/k8s-at-our-homes/helm-charts) Helm charts
- ✉️ Reach me at [admin@feddema.dev](mailto:admin@feddema.dev) or on [LinkedIn](https://www.linkedin.com/in/florisfeddema)

> *Passed every CNCF exam. Still type `kubectl get pods` three times before I believe it.*

## 📌 Featured projects

| Project | Description |
| --- | --- |
| 🏠 [**homelab**](https://github.com/FlorisFeddema/homelab) | My Talos-based Kubernetes homelab, managed fully GitOps-style with Argo CD and Helm. It runs 50+ apps across networking, storage, monitoring, media and home automation. |
| ⎈ [**k8s-at-our-homes/helm-charts**](https://github.com/k8s-at-our-homes/helm-charts) | A shared, community-maintained Helm chart repository for self-hosted apps like Home Assistant, Immich, AdGuard, Gatus and Mealie. |
| 🎬 [**operatarr**](https://github.com/FlorisFeddema/operatarr) | A Kubernetes operator written in Go that deploys and manages the \*arr stack (Sonarr, Radarr, Lidarr, …). |
| 📊 [**extended-ceph-exporter**](https://github.com/FlorisFeddema/extended-ceph-exporter) | A Prometheus exporter written in Go that adds the Ceph/RGW bucket and user metrics missing from the default Rook exporter. |

> *There are 8 letters between the k and the s in k8s, and 50+ apps between me and a good night's sleep.*

## 🏡 The homelab

My [homelab](https://github.com/FlorisFeddema/homelab) is where I experiment with cloud native tooling:

- **OS:** [Talos Linux](https://www.talos.dev/), an immutable, API-driven OS for Kubernetes nodes
- **Networking:** Cilium and UniFi
- **GitOps:** Argo CD app-of-apps with a Helm chart for each product
- **Storage:** Rook-Ceph
- **Observability:** Prometheus, Grafana and custom exporters
- **Dependencies:** kept up to date by Renovate

> *My homelab has 99.9% uptime. The other 0.1% is me "just quickly upgrading Talos".*

## ⎈ k8s-at-our-homes

Together with other homelabbers, I maintain [k8s-at-our-homes/helm-charts](https://github.com/k8s-at-our-homes/helm-charts): a shared set of Helm charts for running self-hosted apps on Kubernetes. Use it, open an issue or send a PR:

```bash
helm repo add k8s-at-our-homes https://k8s-at-our-homes.github.io/helm-charts/
```

Feel free to look around, borrow ideas or open an issue! ⭐
