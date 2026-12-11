# mpg-plex-db-node-swarm

The **L-plex** Plex database node (Media Preview Generator marker agent),
running as a Docker Swarm service on `ore-dock-110-4`.

| Field | Value |
|---|---|
| Portainer host | ore-dock-110-4 (endpoint 3, local swarm) |
| Swarm | True |
| Live service | svc:mpg-plex-db-node-swarm_plex-db-node |
| Git repo | https://github.com/chaseoriginal/mpg-plex-db-node-swarm |
| Upstream image | ghcr.io/stevezau/plex-marker-agent |

## Why this is its own repo

The sibling stack `chaseoriginal/mpg-plex-db-node` deploys the **myplex**
node as a standalone container on `ore-dock-110-2`. This one deploys the
**lplex** node as a swarm service on `ore-dock-110-4`. Portainer stores the
compose-file path on the *git source*, and one source serves one config
path - so two stacks in one repo cannot both point at different compose
files. One repo per stack is the fleet convention and keeps the gitops
poll unambiguous.

## Two things that will silently break this

1. **Both volumes are `external: true`.**
   `triplee-plex-swarm_config` and
   `mpg-plex-db-node_plex-db-node-config` are `driver=local`,
   `scope=local`, and are owned by other stacks on this node. If this stack
   CREATES them it gets EMPTY volumes, and the node comes up healthy
   against a blank Plex database.

2. **Placement is pinned by `node.hostname`, not `node.role`.**
   The Plex database this node writes into is local to `ore-dock-110-4`.
   A role-based pin can land the task on a promoted manager where the
   local volume is empty - healthy, but writing markers into nothing.

## The node key

`NODE_KEY` is the shared secret this node and the Media Preview
Generator app use to authenticate to each other. It lives in the
Portainer stack Env, not in this repo.

## Verifying

```bash
docker service inspect mpg-plex-db-node-swarm_plex-db-node \
  --format '{{.Spec.TaskTemplate.ContainerSpec.Image}}'
docker exec \$(docker ps -q --filter name=mpg-plex-db-node-swarm) \
  python3 -c "import urllib.request;print(urllib.request.urlopen('http://127.0.0.1:9494/v1/health',timeout=5).status)"
```

<!-- deployed 2026-12-10: L-plex marker node adopted into git -->

<!-- gitops verification 2026-12-10 -->
