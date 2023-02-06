- `podman unshare`: can jumping you out of your normal namespace, into the Podman user namespace.
### Rootless volume
- https://www.tutorialworks.com/podman-rootless-volumes/
- anonymous volume with runtime is good to share with `:z` flag.

### Rootless network

allow container to ping internet: run `sudo sysctl -w "net.ipv4.ping_group_range=0 2000000"` on host
- [Github workflow env] network create only supports the bridge driver


