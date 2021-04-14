### Error:

`Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get http://%2Fvar%2Frun%2Fdocker.sock/v1.40/containers/json: dial unix /var/run/docker.sock: connect: permission denied`

### Solution: 

Add yourself as a Docker user

`$ usermod -aG docker user_name`

### Error:


### Solution: