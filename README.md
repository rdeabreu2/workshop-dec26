# Workshop-Dec26

## BGP

### Verify POD network advertisement

Check installed routes:

```
cilium bgp routes -n cilium
```
```
oc exec -it ds/cilium -n cilium -- cilium-dbg shell -- bgp/routes loc ipv4 unicast
```

Check advertised routes

```
cilium bgp routes advertised -n cilium
```
```
oc exec -it ds/cilium -n cilium -- cilium-dbg shell -- bgp/routes out ipv4 unicast
```

Check received routes

```
oc exec -it ds/cilium -n cilium -- cilium-dbg shell -- bgp/routes in ipv4 unicast
```

Check import policy

```
oc -n cilium exec ds/cilium -- cilium-dbg bgp route-policies
```

### Define how YAML files should be updated to advertise Egress IP addresses

BGP must be enabled in the ciliumconfig file:

```
enterprise:
  bgpControlPlane:
    enabled: true
```

For this task we must create three resources:

1.- A BGP Cluster configuration resource that will set the peers for all the nodes (`IsovalentBGPClusterConfig`)
<br/>
2.- Then, a second resource that will allow us to tweak specific bgp session parameters for those peers (`IsovalentBGPPeerConfig`)
<br/>
3.- Finally, a resource who will determine what routes to advertise to the set of peers defined (`IsovalentBGPAdvertisement`)

BGP has been already enabled when installing Isovalent Enterprise, so there is no need to update the helm deployment.

Apply the BGP configs:

```
kubectl create -f - <<EOF
apiVersion: isovalent.com/v1
kind: IsovalentBGPClusterConfig
metadata:
  name: cilium-bgp
spec:
  nodeSelector:
    matchLabels:
      kubernetes.io/os: linux
    matchExpressions:
    - key: service.cilium.io/node
      operator: In
      values:
      - t1
      - t1-t2
  bgpInstances:
  - name: "instance-65000"
    localASN: 65000
    peers:
    - name: "peer-65000-tor1"
      peerASN: 65000
      peerAddress: 172.16.1.254
      peerConfigRef:
        name: "cilium-peer"

---

apiVersion: isovalent.com/v1
kind: IsovalentBGPPeerConfig
metadata:
  name: cilium-peer
spec:
  ebgpMultihop: 1
  families:
  - advertisements:
      matchLabels:
        advertise: bgp
    afi: ipv4
    safi: unicast

---

apiVersion: isovalent.com/v1
kind: IsovalentBGPAdvertisement
metadata:
  name: bgp-advertisements
  labels:
    advertise: bgp
spec:
  advertisements:
    - advertisementType: "Service"
      service:
        addresses:
          - ExternalIP
          - LoadBalancerIP
      selector:                     # <-- select Services to advertise
        matchExpressions:
          - { key: app, operator: In, values: [ productpage ] }
EOF
```

Check that the BGP neighbor connection is `established`

```
cilium bgp peers
```

### Define how YAML files should be updated to advertise Ingress IP addresses

Enable route import in the ciliumconfig file:

```
enterprise:
  featureGate:
    approved:
    - BGPRouteImport
  bgpControlPlane:
    enabled: true
    routeImport:
      enabled: true
```

Restart cilium operator and agent if needed

Reference:
<br/>
https://docs.isovalent.com/iep/latest/configuration-guide/networking/bgp/import-routes-over-bgp.html
<br/>
Create an impoprt policy for the route:

```
apiVersion: isovalent.com/v1
kind: IsovalentBGPPolicy
metadata:
  name: policy-example
spec:
  import:
    statements:
    - conditions:
        prefixesV4:
          matchType: Or
          matches:
          - prefix: 192.0.0.0/8
            minLen: 8
            maxLen: 32
      actions:
        routeAction: Accept
```

Add the policy in the `IsovalentBGPPeerConfig` resource:

```
oc patch isovalentbgppeerconfig cilium-peer --type merge -p '{"spec":{"families":[{"afi":"ipv4","safi":"unicast","advertisements":{"matchLabels":{"advertise":"bgp"}},"importPolicyRef":{"name":"policy-example"}}]}}'
```

## ILB

### Define the load balancer configuration approach based on the T1–T2

Enable ILB values in ciliumconfig file, and label nodes accordingly  as described in:
<br/>
https://docs.isovalent.com/iep/latest/ilb/install/openshift.html
<br/>

```
kubectl create -f - <<EOF
apiVersion: cilium.io/v2
kind: CiliumLoadBalancerIPPool
metadata:
  name: test-pool
  labels:
    bgp: advertise
spec:
  blocks:
  - cidr: 10.37.37.0/24

---
apiVersion: isovalent.com/v1alpha1
kind: LBVIP
metadata:
  name: vip-example
  namespace: default
spec:
  ipv4Request: 10.37.37.1

---

apiVersion: isovalent.com/v1alpha1
kind: LBService
metadata:
  name: example-lb
  namespace: default
spec:
  applications:
    tcpProxy:
      routes:
      - backendRef:
          name: productpage
  port: 8000
  vipRef:
    name: vip-example

---

apiVersion: isovalent.com/v1alpha1
kind: LBBackendPool
metadata:
  name: productpage
  namespace: default
spec:
  backendType: K8sService
  backends:
  - k8sServiceRef:
      name: productpage
    port: 9080
  healthCheck:
    healthyThreshold: 2
    intervalSeconds: 10
    tcp: {}
    timeoutSeconds: 2
    unhealthyThreshold: 2
EOF
```

Advertise the pool based on the label:
<br/>
Reference:
<br/>
https://docs.isovalent.com/iep/latest/ilb/integrate/bgp-and-bfd.html#establish-bgp-and-bfd-sessions-between-isovalent-load-balancer-and-a-peer
<br/>

```
tee -a patch.yml <<EOF
spec:
  advertisements:
  - advertisementType: Service
    selector:
      matchExpressions:
      - key: app
        operator: In
        values:
        - productpage
    service:
      addresses:
      - ExternalIP
      - LoadBalancerIP
  - advertisementType: Service
    service:
      addresses:
      - LoadBalancerIP
    selector:
      matchExpressions:
        - key: loadbalancer.isovalent.com/vip-name
          operator: Exists
EOF
```

```
oc patch isovalentbgpadvertisement bgp-advertisements --type=merge --patch-file patch.yml
```

Check ILB status:

```
cilium lb status -n kube-system -n cilium
```
