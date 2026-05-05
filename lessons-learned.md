# Lessons Learned

Real issues encountered while building this homelab and how they were resolved. This is what makes a homelab valuable — the failures teach more than the successes.

---

## 1. Ubuntu Server WiFi — no networking tools on minimal install

**Problem:** Ubuntu Server minimal install doesn't include `wpasupplicant`, `dhclient`, or `nmcli`. After installation the machine had no internet connectivity and couldn't install packages to fix itself — classic chicken and egg problem.

**Solution:** Switched to Ubuntu Desktop which includes NetworkManager with GUI WiFi setup during the installer itself. Desktop uses slightly more RAM but on a 16GB machine this is irrelevant. For headless servers in future — use an ethernet cable during initial setup, then configure WiFi via netplan after packages are installed.

**Lesson:** Always have an ethernet cable available for server provisioning. WiFi on servers is a secondary concern.

---

## 2. k3s kubectl requires sudo by default

**Problem:** `kubectl get nodes` returned permission denied without sudo. The k3s kubeconfig at `/etc/rancher/k3s/k3s.yaml` is owned by root.

**Solution:**
```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
chmod 600 ~/.kube/config
export KUBECONFIG=~/.kube/config
```

**Lesson:** k3s doesn't configure kubectl for non-root users automatically. Always copy and chown the kubeconfig after installation.

---

## 3. Grafana port-forward — service port 0 error

**Problem:** `kubectl port-forward svc/monitoring-grafana 3000:80` returned "service does not have a service port 0".

**Root cause:** The port-forward syntax `3000:80` was being parsed incorrectly — the colon was interpreted as a range separator in some contexts.

**Solution:** Verified the actual service name and port with `kubectl get svc -n monitoring` then used the explicit syntax:
```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80 --address 0.0.0.0
```

**Lesson:** Always verify service names and ports with `kubectl get svc` before port-forwarding. Service names in Helm charts often include the release name as a prefix.

---

## 4. Ubuntu dual boot partition setup

**Problem:** Ubuntu Server installer showed "Mount a filesystem at /" error — couldn't select the unallocated partition created in Windows Disk Management.

**Root cause:** The installer's "Use an entire disk" option doesn't show unallocated space as a separate device. The custom storage layout option was needed, and the 130GB unallocated space showed as a partition within the existing disk.

**Solution:** Used custom storage layout, selected the existing ESP partition (1GB) as `/boot/efi`, and formatted the unallocated partition as ext4 mounted at `/`. The key was changing the mount point from `/home` (default suggestion) to `/`.

**Lesson:** Always use custom storage layout for dual boot. The automated options assume you want to use the entire disk.

---

## 5. Netplan WiFi YAML indentation

**Problem:** `netplan generate` returned "invalid YAML — inconsistent indentation" errors.

**Root cause:** YAML requires exact space-based indentation. Mixing tabs and spaces or inconsistent spacing causes parse failures. The nano editor was inserting tabs in some cases.

**Solution:** Used heredoc to write the file directly, bypassing the editor entirely:
```bash
sudo bash -c 'cat > /etc/netplan/00-installer-config.yaml << EOF
network:
  version: 2
  wifis:
    wlp2s0:
      dhcp4: true
      access-points:
        "NetworkName":
          password: "password"
EOF'
```

**Lesson:** For YAML files in critical system configs, use heredoc or `tee` rather than interactive editors to avoid whitespace issues. Validate with `netplan generate` before applying.

---

## 6. Helm chart release naming

**Problem:** Several `kubectl` commands failed because the Helm release name was used as a prefix in service and deployment names. For example `monitoring-grafana` not just `grafana`.

**Solution:** Always check actual resource names after Helm installs:
```bash
kubectl get all -n monitoring
```

**Lesson:** Helm prepends the release name to all resources. If you install with `helm install monitoring ...` then grafana becomes `monitoring-grafana`. Name your releases accordingly or expect long names.

---

## Future Improvements

- [ ] Add multi-node cluster (3x nodes for HA)
- [ ] Configure external-dns for automatic DNS management
- [ ] Set up Keycloak for SSO across all services
- [ ] Implement OPA Gatekeeper for policy enforcement
- [ ] Add Loki for log aggregation alongside Prometheus metrics
- [ ] Configure Velero with real S3 storage (Backblaze B2)
- [ ] Set up Renovate bot for automated dependency updates
