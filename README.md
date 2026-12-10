> **About this fork**
>
> This fork is a working example of my [reusable app build template](https://github.com/sheriffmj/sadia_vpc/blob/main/.github/workflows/reusable-app-build.yml). The caller is [`.github/workflows/build.yml`](.github/workflows/build.yml): one job per service, pinned to a template commit SHA. Upstream's Docker Hub workflows were removed.
>
> **What the pipeline does:** for vote (Python), result (Node) and worker (.NET), it builds the image with a registry-backed BuildKit cache and scans it with Trivy. It pushes to GHCR only when the scan passes, and never from pull requests. A HIGH or CRITICAL finding with a fix available fails the build.
>
> **What the scan gate caught on the first run, and the fixes:**
>
> | Service | Found | Cause | Fix |
> |---|---|---|---|
> | vote | 11 HIGH | Unpatched Debian packages; old copies bundled inside setuptools | `apt-get upgrade` in the image; removed setuptools after install |
> | result | 37 (36 HIGH, 1 CRITICAL) after leaving Node 18 | Old Express and Socket.IO dependencies; npm's bundled `tar` | Refreshed `package-lock.json`; removed npm from the runtime image |
> | worker | 55 (48 HIGH, 7 CRITICAL) | .NET 7 (end of life) on Debian 11; old Npgsql and Redis client | Moved to .NET 10 LTS; updated Npgsql and StackExchange.Redis; `apt-get upgrade` in the runtime image |
>
> All 3 images now pass with 0 fixable HIGH or CRITICAL findings, and the app was checked end to end with `docker compose`.
>
> **Build cache:** the Build image step, cold vs fully cached (rerun of the same commit):
>
> | Service | Cold | Cached |
> |---|---|---|
> | vote | 32s | 10s |
> | result | 38s | 15s |
> | worker | 36s | 15s |
>
> The remaining 10–15s is fixed overhead: starting the builder, and importing and exporting the cache. On a normal commit, the dependency layers hit and only the code layers rebuild.
>
> **Images:** `ghcr.io/sheriffmj/voting-app-vote`, `-result` and `-worker`, tagged with the commit SHA.
>
> The original README follows.

---

# Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.
