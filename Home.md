* Look into docker containers listening on port 2375/2376

* Ensure no port mappings below 1024

* docker inspect --format='{{.HostConfig.Isolation}}' [container_name]
  -> If the output from this is "process" it might be worth mentioning.

* Check permissions at:
  * C:/Windows/System32/containers (.def files here can change the security configuration of the container)  
  * C:\ProgramData\Docker\config\daemon.json has the docker daemon configuration so permissions here are very important
  * C:\Windows\System32\containers\wsc.def contains the settings of what containers can access, such as allowing a container to access a USB port for dongle access. This file applies those changes to all containers running on a host

    "So I'd say it could be worth checking that the def files were owned and could only be changed by an administrator

    for wsc.def If i recall correctly things like access to hardware can get exposed in there, so checking to see if access to hardware devices from containers has been added would be a good one"


* Dangerous commands being used: E.g. Invoke-WebRequest

* Look into mounted npipe:////./pipe/docker_engine

* Looking at attached profiles depending on the information sensitivity of the container

* Check docker history for insecure commands, e.g. Invoke-WebRequest

* Check if there are any patches pending in the container

* Verify images have health checks

* Ensure docker ADD is not used in docker history. Docker COPY should be used
* Ensure docker secrets are not included in docker history

* Check how authenticity of packages is being checked, e.g. using GPG or other secure package mechanisms

* Check there are no ports below 104 mapped to the container

* Ensure network namespace is not shared, i.e. --nethost is not enabled

* Ensure containers have a limit on memory, without which the host could go through a DOS


DOCKER SWARM
* Secrets are persisted in the container's root disk while it is running, and removed when it is stopped. Images should only be built from stopped containers. Mitigation would be encrypting the drive with bitlocker.