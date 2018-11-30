Trigger (re)orchestration:
```sh
docker exec -it "$( docker ps -qf name=salt-master )" salt-run state.orchestrate orch.kubernetes
```