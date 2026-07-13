### No dockerd
Podman doesn't run a daemon like Docker does, so [there's no docker.sock to mount](https://github.com/containers/podman/issues/6015#issuecomment-620567391) (unless you're also running docker in parallel on the same host).
podman直接调用OCI runtime（runC），通过common作为容器进程的管理工具，但不需要dockerd这种以root身份运行的守护进程。
- 对应的，podman使用 [`podman system service --time 0`](https://docs.podman.io/en/latest/markdown/podman-system-service.1.html)，并独立使用socket `unix://$XDG_RUNTIME_DIR/podman/podman.sock`
- 或者可以使用非系统层级，而是用户层级的systemctl服务：`systemctl --user enable --now podman.socket`
- 或者使用podman machine来转发API
  - 运行[init](https://github.com/davidkhala/podman-manager/blob/main/init)
  - API forwarding listening on: `npipe:////./pipe/docker_engine`
  - Docker API clients default to this address. You do not need to set DOCKER_HOST.
  
### No default permission for port # <1024
```podman run  -d -p 80:80 httpd``` 
will see `listen tcp 0.0.0.0:80: bind: permission denied`. consider solutions
- use port >= 1024
- 配置echo 'net.ipv4.ip_unprivileged_port_start=80' >> /etc/sysctl.conf后可以映射大于等于80的端口

### `exec` not inline run
Before running exec, you need a manual step, make sure you do have a running container. 
- Do like `podman run --rm --detach --name busybox busybox sleep infinity`

### Host network access
- Unlike Docker, Podman does not support the `podman run --add-host=host.docker.internal:host-gateway...` syntax.
- Instead, `host.containers.internal` is predefined and cannot be customized.
