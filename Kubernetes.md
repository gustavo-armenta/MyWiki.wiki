A Kubernetes cluster consists of two types of resources:
- The Master coordinates the cluster
- Nodes are the workers that run applications

The master has kubeadm, coordinates all activities in your cluster, such as scheduling applications, maintaining applications' desired state, scaling applications, and rolling out new updates.
Each node has a kubelet, which is an agent for managing the node and communicating with the Kubernetes master. The node should also have tools for handling container operations, such as Docker or rkt. A Kubernetes cluster that handles production traffic should have a minimum of three nodes.

A Pod represents a group of one or more application containers, and some shared resources for those containers. Those resources include:
- Shared storage, as Volumes
- Networking, as a unique cluster IP address
- Information about how to run each container, such as the container image version or specific ports to use

Although each Pod has a unique IP address, those IPs are not exposed outside the cluster without a Service. Services allow your applications to receive traffic. Services can be exposed in different ways by specifying a  `type`  in the ServiceSpec:

-   _ClusterIP_  (default) - Exposes the Service on an internal IP in the cluster. This type makes the Service only reachable from within the cluster.
-   _NodePort_  - Exposes the Service on the same port of each selected Node in the cluster using NAT. Makes a Service accessible from outside the cluster using  `<NodeIP>:<NodePort>`. Superset of ClusterIP.
-   _LoadBalancer_  - Creates an external load balancer in the current cloud (if supported) and assigns a fixed, external IP to the Service. Superset of NodePort.
-   _ExternalName_  - Exposes the Service using an arbitrary name (specified by  `externalName`  in the spec) by returning a CNAME record with the name. No proxy is used. This type requires v1.7 or higher of  `kube-dns`.

ConfigMaps are useful for storing and sharing non-sensitive, unencrypted configuration information. To use sensitive information in your clusters, you must use Secrets. When a secret being already consumed in a volume is updated, projected keys are eventually updated as well. Kubelet is checking whether the mounted secret is fresh on every periodic sync. However, it is using its local cache for getting the current value of the Secret.

## Cluster
```
$ kubectl cluster-info
Kubernetes master is running at https://172.17.0.149:8443
KubeDNS is running at https://172.17.0.149:8443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

## Node
```
$ kubectl get nodes
NAME       STATUS   ROLES    AGE   VERSION
minikube   Ready    master   99s   v1.13.3
```

## Deployment
```
$ kubectl run kubernetes-bootcamp --image=gcr.io/google-samples/kubernetes-bootcamp:v1 --port=8080
kubectl run --generator=deployment/apps.v1 is DEPRECATED and will be removed in a future version. Use kubectl run --generator=run-pod/v1 or kubectl create instead.
deployment.apps/kubernetes-bootcamp created

$ kubectl get deployments
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
kubernetes-bootcamp   0/1     1            0           0s

$ kubectl delete deployments kubernetes-bootcamp
deployment.extensions "kubernetes-bootcamp" deleted
```

## Deployment scale
```
$ kubectl get deployments
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
kubernetes-bootcamp   1/1     1            1           14m

$ kubectl scale deployments/kubernetes-bootcamp --replicas=4
deployment.extensions/kubernetes-bootcamp scaled

$ kubectl get deployments
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
kubernetes-bootcamp   4/4     4            4           14m
```

## Deployment rolling and rollout
```
$ kubectl get deployments
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
kubernetes-bootcamp   4/4     4            4           11s

$ kubectl get pods
NAME                                   READY   STATUS    RESTARTS   AGE
kubernetes-bootcamp-6bf84cb898-8kprm   1/1     Running   0          9s
kubernetes-bootcamp-6bf84cb898-kth7n   1/1     Running   0          9s
kubernetes-bootcamp-6bf84cb898-lmz2b   1/1     Running   0          9s
kubernetes-bootcamp-6bf84cb898-sps8m   1/1     Running   0          9s

$ kubectl set image deployments/kubernetes-bootcamp kubernetes-bootcamp=jocatalin/kubernetes-bootcamp:v2
deployment.apps/kubernetes-bootcamp image updated

$ kubectl get pods
NAME                                   READY   STATUS        RESTARTS   AGE
kubernetes-bootcamp-5bf4d5689b-fg85n   1/1     Running       0          16s
kubernetes-bootcamp-5bf4d5689b-m5hbl   1/1     Running       0          16s
kubernetes-bootcamp-5bf4d5689b-p7znv   1/1     Running       0          17s
kubernetes-bootcamp-5bf4d5689b-vrvm5   1/1     Running       0          17s
kubernetes-bootcamp-6bf84cb898-8kprm   1/1     Terminating   0          49s
kubernetes-bootcamp-6bf84cb898-kth7n   1/1     Terminating   0          49s
kubernetes-bootcamp-6bf84cb898-lmz2b   1/1     Terminating   0          49s
kubernetes-bootcamp-6bf84cb898-sps8m   1/1     Terminating   0          49s

$ kubectl rollout status deployments/kubernetes-bootcamp
deployment "kubernetes-bootcamp" successfully rolled out

$ kubectl rollout undo deployments/kubernetes-bootcamp
deployment.apps/kubernetes-bootcamp rolled back
```

## Pod
```
$ kubectl get pods
NAME                                   READY   STATUS    RESTARTS   AGE
kubernetes-bootcamp-6bf84cb898-7x9zf   1/1     Running   0          26s

$ kubectl describe pods
Name:               kubernetes-bootcamp-6bf84cb898-7x9zf
Namespace:          default
Priority:           0
PriorityClassName:  <none>
Node:               minikube/172.17.0.121
Start Time:         Thu, 23 May 2019 21:28:04 +0000
Labels:             pod-template-hash=6bf84cb898
                    run=kubernetes-bootcamp
Annotations:        <none>
Status:             RunningIP:                 172.18.0.4
Controlled By:      ReplicaSet/kubernetes-bootcamp-6bf84cb898
Containers:
  kubernetes-bootcamp:
    Container ID:   docker://1391277e789f1f51815c5412327ca87b591061196f95c4526fedde5564545d22
    Image:          gcr.io/google-samples/kubernetes-bootcamp:v1
    Image ID:       docker-pullable://jocatalin/kubernetes-bootcamp@sha256:0d6b8ee63bb57c5f5b6156f446b3bc3b3c143d233037f3a2f00e279c8fcc64af
    Port:           8080/TCP
    Host Port:      0/TCP
    State:          Running
      Started:      Thu, 23 May 2019 21:28:06 +0000
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from default-token-sg6lm (ro)
Conditions:
  Type              Status
  Initialized       True
  Ready             True
  ContainersReady   True
  PodScheduled      True
Volumes:
  default-token-sg6lm:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  default-token-sg6lm
    Optional:    false
QoS Class:       BestEffort
Node-Selectors:  <none>
Tolerations:     node.kubernetes.io/not-ready:NoExecute for 300s
                 node.kubernetes.io/unreachable:NoExecute for 300s

$ kubectl logs $POD_NAME
Kubernetes Bootcamp App Started At: 2019-05-23T21:28:06.600Z | Running On:  kubernetes-bootcamp-6bf84cb898-7x9zf

Running On: kubernetes-bootcamp-6bf84cb898-7x9zf | Total Requests: 1 | App Uptime: 128.401 seconds | Log Time: 2019-05-23T21:30:15.001Z

$ kubectl exec $POD_NAME env
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
HOSTNAME=kubernetes-bootcamp-6bf84cb898-7x9zf
KUBERNETES_SERVICE_HOST=10.96.0.1
KUBERNETES_SERVICE_PORT=443
KUBERNETES_SERVICE_PORT_HTTPS=443
KUBERNETES_PORT=tcp://10.96.0.1:443
KUBERNETES_PORT_443_TCP=tcp://10.96.0.1:443
KUBERNETES_PORT_443_TCP_PROTO=tcp
KUBERNETES_PORT_443_TCP_PORT=443
KUBERNETES_PORT_443_TCP_ADDR=10.96.0.1
NPM_CONFIG_LOGLEVEL=info
NODE_VERSION=6.3.1
HOME=/root

$ kubectl exec -ti $POD_NAME bash
root@kubernetes-bootcamp-6bf84cb898-7x9zf:/#
```

## Pod label
```
$ kubectl get pods -l run=kubernetes-bootcamp
NAME                                   READY   STATUS    RESTARTS   AGE
kubernetes-bootcamp-6bf84cb898-2c89d   1/1     Running   0          15m

$ kubectl get services -l run=kubernetes-bootcamp
NAME                  TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
kubernetes-bootcamp   NodePort   10.110.108.49   <none>        8080:31357/TCP   13m

$ export POD_NAME=$(kubectl get pods -o go-template --template '{{range .items}}{{.metadata.name}}{{"\n"}}{{end}}')
$ POD_NAME=$POD_NAME
POD_NAME=kubernetes-bootcamp-6bf84cb898-2c89d

$ kubectl label pod $POD_NAME app=v1
pod/kubernetes-bootcamp-6bf84cb898-2c89d labeled

$ kubectl describe pods $POD_NAME
Name:               kubernetes-bootcamp-6bf84cb898-2c89d
Namespace:          default
Priority:           0
PriorityClassName:  <none>
Node:               minikube/172.17.0.138
Start Time:         Thu, 23 May 2019 21:53:47 +0000
Labels:             app=v1
                    pod-template-hash=6bf84cb898
                    run=kubernetes-bootcamp
Annotations:        <none>
Status:             Running

$ kubectl get pods -l app=v1
NAME                                   READY   STATUS    RESTARTS   AGE
kubernetes-bootcamp-6bf84cb898-2c89d   1/1     Running   0          16m
```
## Pod curl
```
$ kubectl proxy
Starting to serve on 127.0.0.1:8001

$ export POD_NAME=$(kubectl get pods -o go-template --template '{{range .items}}{{.metadata.name}}{{"\n"}}{{end}}')
$ echo POD_NAME=$POD_NAME
POD_NAME=kubernetes-bootcamp

$ curl http://localhost:8001/api/v1/namespaces/default/pods/$POD_NAME/proxy/
Hello Kubernetes bootcamp! | Running on: kubernetes-bootcamp | v=1
```

## Service
```
$ kubectl get services
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   2m25s

$ kubectl expose deployment/kubernetes-bootcamp --type="NodePort" --port 8080
service/kubernetes-bootcamp exposed

$ kubectl get services
NAME                  TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
kubernetes            ClusterIP   10.96.0.1       <none>        443/TCP          3m4s
kubernetes-bootcamp   NodePort    10.110.108.49   <none>        8080:31357/TCP   14s

$ kubectl describe services/kubernetes-bootcamp
Name:                     kubernetes-bootcamp
Namespace:                default
Labels:                   run=kubernetes-bootcamp
Annotations:              <none>
Selector:                 run=kubernetes-bootcamp
Type:                     NodePort
IP:                       10.110.108.49
Port:                     <unset>  8080/TCP
TargetPort:               8080/TCP
NodePort:                 <unset>  31357/TCP
Endpoints:                172.18.0.4:8080
Session Affinity:         None
External Traffic Policy:  Cluster
Events:                   <none>

$ export NODE_PORT=$(kubectl get services/kubernetes-bootcamp -o go-template='{{(index .spec.ports 0).nodePort}}')
$ echo NODE_PORT=$NODE_PORT
NODE_PORT=31357

$ curl $(minikube ip):$NODE_PORT
Hello Kubernetes bootcamp! | Running on: kubernetes-bootcamp-6bf84cb898-2c89d | v=1

$ kubectl delete service -l run=kubernetes-bootcamp
service "kubernetes-bootcamp" deleted

$ kubectl get services
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   20m

$ curl $(minikube ip):$NODE_PORT
curl: (7) Failed to connect to 172.17.0.138 port 31357: Connection refused

$ kubectl exec -ti $POD_NAME curl localhost:8080
Hello Kubernetes bootcamp! | Running on: kubernetes-bootcamp-6bf84cb898-2c89d | v=1
```
## ConfigMap
To create a ConfigMap from one or more files, use `--from-file`. You specify files in any plaintext format, such as `.properties`, `.txt`, or `.env`, as long as the files contain key-value pairs.
```
kubectl create configmap [NAME] --from-file [/PATH/TO/FILE.PROPERTIES] --from-file [/PATH/TO/FILE2.PROPERTIES]

kubectl create configmap [NAME] --from-file [/PATH/TO/DIRECTORY]
```
Use the ConfigMap as a mounted volume
```
apiVersion: v1
kind: Pod
metadata:
  name: dapi-test-pod
spec:
  containers:
    - name: test-container
      image: k8s.gcr.io/busybox
      command: [ "/bin/sh", "-c", "ls /etc/config/" ]
      volumeMounts:
      - name: config-volume
        mountPath: /etc/config
  volumes:
    - name: config-volume
      configMap:
        name: config-map-name
  restartPolicy: Never
```

##  Secrets
```
$ kubectl get secrets
NAME                  TYPE                                  DATA   AGE
default-token-hccwf   kubernetes.io/service-account-token   3      5m32s

$ kubectl create secret docker-registry dockerconfig --docker-server=registry-server --docker-username=name --docker-password=pword --docker-email=my@email.com
secret/dockerconfig created

$ kubectl get secrets
NAME                  TYPE                                  DATA   AGE
default-token-n9h5n   kubernetes.io/service-account-token   3      97s
dockerconfig          kubernetes.io/dockerconfigjson        1      8s

$ cat <<EOF >./appSettings.json
{
  "username": "test",
  "password": "test"
}
EOF

$ kubectl create secret generic secrets --from-file=./appSettings.json

$ vi mypod-secrets.yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
  - name: mypod
    image: redis
    volumeMounts:
    - name: foo
      mountPath: "/etc/secrets"
      readOnly: true
  volumes:
  - name: foo
    secret:
      secretName: secrets

$ kubectl apply -f ./mypod-secrets.yaml

$ kubectl exec mypod cat /etc/secrets/appSettings.json
{
  "username": "test",
  "password": "test"
}
```

## Manifest files
```
kubectl apply -f https://k8s.io/examples/application/guestbook/redis-master-deployment.yaml
kubectl apply -f https://k8s.io/examples/application/guestbook/redis-master-service.yaml
kubectl apply -f https://k8s.io/examples/application/guestbook/redis-slave-deployment.yaml
kubectl apply -f https://k8s.io/examples/application/guestbook/redis-slave-service.yaml
kubectl apply -f https://k8s.io/examples/application/guestbook/frontend-deployment.yaml
kubectl apply -f https://k8s.io/examples/application/guestbook/frontend-service.yaml
```