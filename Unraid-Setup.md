Due to some changes in Unraid adopting CGroup v2, some additional flags may be needed. Here's the current flags I use to run the container on Unraid 6.12.4. This has been running nominally for months. 

```sh
docker run
  -d
  --name='mullvadvpn'
  --ip='172.22.254.254'
  --privileged=true
  -e TZ="America/Los_Angeles"
  -e HOST_OS="Unraid"
  -e HOST_CONTAINERNAME="mullvadvpn"
  -e 'VPN_INPUT_PORTS'='8080,8888,9118'
  -e 'VPN_ALLOW_FORWARDING'='true'
  -e 'MICROSOCKS_ENABLE'='true'
  -e 'DEBUG'='true'
  -e 'MICROSOCKS_AUTH_NONE'='true'
  -e 'TINYPROXY_ENABLE'='true'
  -l net.unraid.docker.managed=dockerman
  -l net.unraid.docker.icon='https://mullvad.net/apple-touch-icon.png'
  -p '8080:8080/tcp'
  -p '9118:9118/tcp'
  -p '8888:8888/tcp'
  -v '/mnt/user/appdata/mullvadvpn/etc-mullvadvpn/':'/etc/mullvad-vpn/':'rw'
  -v '/mnt/user/appdata/mullvadvpn/custom-init.d/':'/etc/custom-init.d':'ro'
  -v '/mnt/user/appdata/mullvadvpn/var-cache/':'/var/cache/mullvad-vpn':'rw'
  -v '/sys/fs/cgroup':'/sys/fs/cgroup':'rw'
  --cgroupns host
  --security-opt seccomp=unconfined
  --tmpfs /tmp
  --tmpfs /run
  --tmpfs /run/lock
  --restart=always
  --log-opt max-size=1m
  --ulimit nofile=80000:90000 'ghcr.io/gvkhna/docker-mullvadvpn'
b5fc879064cc290fad65ce8debf08f68453a634824e3dbd3456a27bd6301c600
```

#### Extra Parameters
```sh
--cgroupns host --security-opt seccomp=unconfined --tmpfs /tmp --tmpfs /run --tmpfs /run/lock --restart=always --log-opt max-size=1m --ulimit nofile=80000:90000
```