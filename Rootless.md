- `podman unshare`: can jumping you out of your normal namespace, into the Podman user namespace.
### Rootless volume
- [anonymous volume](https://www.tutorialworks.com/podman-rootless-volumes/) with runtime is good to share with `:z` flag.
- [named volume](https://www.techrepublic.com/article/create-manage-container-volumes-podman/) cannot point to an defined path. 


### Rootless network

allow container to ping internet: run `sudo sysctl -w "net.ipv4.ping_group_range=0 2000000"` on host
- [Github workflow env] network create only supports the bridge driver


