# Music-Separation-as-a-service (MSaaS)
![separation](images/music_separation.png)

## Overview
This project deploys a Kubernetes cluster that provides a REST API for an automatic music separation service. It processes MP3 files to separate them into distinct tracks (vocals, drums, bass, other) and prepares them for retrieval.

**Resources:**
* [Kubernetes Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
* [Kubernetes Tutorial](https://github.com/cu-csci-4253-datacenter/kubernetes-tutorial) (Helpful for understanding deployment concepts)

You will deploy containers providing the following services:

+ **rest** - The REST frontend accepts API requests for analysis and handles queries concerning MP3s. It queues tasks to workers using `redis`.
+ **worker** - Worker nodes receive work requests to analyze MP3s and cache results in a cloud object store (Min.io).
+ **redis** - A Redis deployment provides the database server for queuing and logging.

### Waveform Source Separation Analysis
The worker utilizes [Demucs](https://github.com/facebookresearch/demucs), an open-source waveform source separation library from Facebook. This is implemented as a micro-service due to the high computational cost and time required for separation (approx. 3-4x the song duration).

### Architecture & Setup
You will need a Kubernetes cluster. For development, a local setup (Docker Desktop, Minikube, etc.) is recommended before deploying to a cloud environment like GKE.

### Cloud Object Storage
Min.io is used to store both the source MP3 files and the separated output tracks. This avoids sending large files through Redis.
* [Min.io Python API](https://min.io/docs/minio/linux/developers/python/API.html)

The system uses two buckets:
* `queue`: Holds objects containing MP3 songs to process.
* `output`: Holds the results ready for download.

![buckets](images/buckets.png)

The "output" bucket contains objects named `<songhash>-<track>.mp3`:
![output bucket image](images/output-bucket.png)

## Component Details

### REST API and Interface

The `rest-server` deployment makes the API externally available. It implements a Flask server responding to the following routes:

**Routes:**
+ `/apiv1/separate` [POST] - Accepts JSON base64 encoded MP3 data. Queues the work and returns a unique identifier (`songhash`).
+ `/apiv1/queue/` [GET] - Returns the list of queued entries.
+ `/apiv1/track/<songhash>/track` [GET] - Retrieves a specific track (`base.mp3`, `vocals.mp3`, `drums.mp3`, `other.mp3`) as a binary download.
+ `/apiv1/remove/<songhash>/track` [GET] - Removes the corresponding track.

Sample output from a solution using the examples in `sample-requests.py`:
```
Response to http://localhost:500/apiv1/separate => {
        "hash": "e5f013b19e55e5b7354eaf303c86b2b93f1d2847d8c9fa58c77a0add", 
        "reason": "Song enqueued for separation"
}
Response to http://localhost:5000/apiv1/queue request is
{
    "queue": [
        "e5f013b19e55e5b7354eaf303c86b2b93f1d2847d8c9fa58c77a0add"
    ]
}
```

**Ingress**:
Large file uploads require specific ingress annotations:
```
nginx.ingress.kubernetes.io/proxy-body-size: 16m
```

On GKE, you can use a "load balancer" as the ingress. You may need specific annotations in your ingress:
```
annotations:
  kubernetes.io/ingress.class: "gce"
```
And your service may need to be of type `NodePort`. The GKE load balancer also checks for "health" (responses to `/`), so ensure your app responds to `/`.

### Waveform Separation Worker

The worker listens to the `toWorkers` Redis list, retrieves the MP3, and performs separation.

**Implementation Details:**
+ Uses the [Demucs](https://github.com/facebookresearch/demucs) library.
+ Can use [existing Demucs Docker images](https://github.com/xserrat/docker-facebook-demucs) as a base.
+ Executes separation via `python3 -m demucs.separate`.
+ output files are stored in Min.io.

The worker will use the [Facebook DEMUCS](https://github.com/facebookresearch/demucs/blob/main/demucs/separate.py) software.
To save time, you can [use an existing DEMUCS docker images](https://github.com/xserrat/docker-facebook-demucs) that is the container resulting from [this Dockerfile](https://github.com/xserrat/docker-facebook-demucs/blob/main/Dockerfile). You can use this as a base image.

**Waveform Separation Analysis**:
The [DEMUCS Docker image](https://github.com/xserrat/docker-facebook-demucs) README indicates usage.
The critical part is running `"python3 -m demucs.separate --out /data/output /data/input/$(track)"`.
The DEMUCS program will leave the output in a directory with four files -- one for each track.
You would then retrieve those files and place them in the Min.io storage system.
Rather than trying to "call" the DEMUCS code from within my Python worker, you can use `os.system(....)` or `subprocess` to execute it as a separate program.

### Redis Database
We provide a single-pod deployment that provides a Redis database and a service called `redis`.
Note: If you delete your redis pod, the database will also be deleted because we didn't provide a volume for the data. This is acceptable for this lab.

### Logging
We've provided a Dockerfile and deployment for a logging service.
The logging service uses Redis list data-types (`lpush` to add, `blpop` to read).
Useful code snippet for logging from other services:
```python
infoKey = "{}.rest.info".format(platform.node())
def log_info(message, key=infoKey):
    print("INFO:", message, file=sys.stdout)
    redisClient = redis.StrictRedis(host=redisHost, port=redisPort, db=0)
    redisClient.lpush('logging', f"{infoKey}:{message}")
```

### Min.io
I found it useful to deploy [min.io](http://min.io) locally using the [directions in the Kubernetes tutorial](https://github.com/cu-csci-4253-datacenter/kubernetes-tutorial/tree/master/06-minio). Set up an `ExternalName` service definition to specify the Min.io host as `minio` in your applications.

## Suggested Development Steps

First, ***it's important to understand that the DEMUCS application consumes a lot of memory***. You should test with the short data samples and only use a single Worker node at first.

You should first deploy the `redis` provided deployments. We've provided a script `deploy-local-dev.sh` that does this and enables *port forwarding*.

Unlike previous labs, we've dropped `rabbitmq`. Instead, we suggest you use [Redis list data-types](https://redis.io/docs/data-types/lists/) to provide events to the worker (`lpush`/`blpop`).

Although not explicitly required in production, we have provided [a simple python program `logs/log.py`](logs/logs.py) that connects to the `logging` key in database 0 of Redis.

Following that, you should construct the `rest` server. Lastly, start on the `worker`. We recommend that you develop your worker on your laptop because that reduces the number of times you need to build and push containers; to do this, you would port-forward the redis connection to your laptop.

When you deploy things in Kubernetes, you should use version numbers for your container images.

### Port Forwarding

While you're developing your rest and worker programs, you may want to do development on your local computer while still using the `minio` and `redis` nodes in your Kubernetes cluster. You can do this using `kubectl port-forward`.
```
kubectl port-forward --address 0.0.0.0 service/redis 6379:6379 &
kubectl port-forward --namespace minio-ns svc/myminio-proj 9000:9000 &
```
The script `deploy-local-dev.sh` both deploys `redis` and then sets up port-forwarding for you for `redis` and `minio`.

### Sample Data
We've produced two programs `sample-requests.py` and `short-sample-requests.py` that make some sample requests.

Processing an MP3 file takes a while - they also take a fair amount of memory (at least 6GB in my experience). You're encouraged to use the `short-sample-requests.py` examples on your laptop and then try the longer samples when using GKE.
