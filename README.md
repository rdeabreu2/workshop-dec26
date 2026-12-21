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

> [!NOTE]
> Use `service.cilium.io/node: "t1-t2"` for the nodeSelector label instead of what it is shown in the docs

Edit the ingresscontroller to restric it to one of the nodes (otherwise envoy will clash when trying to listen in the same ports). Then label the node accordingly

```
oc get ingresscontroller -n openshift-ingress-operator default
```
```
    nodePlacement:
      nodeSelector:
        matchLabels:
          ingress: restricted
```
```
oc label node <ingress-node> ingress=restricted
```

Label the two other nodes accordingly:

```
oc label node <node-name> service.cilium.io/node=t1-t2
```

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
  - cidr: 10.0.37.0/24

---
apiVersion: isovalent.com/v1alpha1
kind: LBVIP
metadata:
  name: cilium
  namespace: hubble-timescape
spec:
  ipv4Request: 10.0.37.1

---

apiVersion: isovalent.com/v1alpha1
kind: LBService
metadata:
  name: timescape
  namespace: hubble-timescape
spec:
  applications:
    tcpProxy:
      routes:
      - backendRef:
          name: timescape
  port: 80
  vipRef:
    name: cilium

---

apiVersion: isovalent.com/v1alpha1
kind: LBBackendPool
metadata:
  name: timescape
  namespace: hubble-timescape
spec:
  backendType: K8sService
  backends:
  - k8sServiceRef:
      name: hubble-timescape-ui
    port: 80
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

## Telemetry and monitoring

Follow procedure detailed at:
<br/>
https://docs.isovalent.com/iep/latest/timescape/installations/install-hubble-timescape-on-openshift.html
<br/>

For the Timescape resource, there is a lite installation example below:

```
apiVersion: isovalent.com/v1alpha1
kind: TimescapeConfig
metadata:
  name: timescapeconfig
spec:
  namespace: hubble-timescape
  timescape:
    lite:
      enabled: true
      resources:
        requests:
          cpu: 300m
          memory: 256Mi
      clickhouse:
        resources:
          requests:
            cpu: 700m
            memory: 8Gi
```

Configure Cilium for Stream API Export:
<br/>
https://docs.isovalent.com/iep/latest/operations-guide/features/event-export/timescape.html#configure-cilium-for-stream-api-export
<br/>
