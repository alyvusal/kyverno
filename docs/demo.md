# [Quickstart](https://kyverno.io/docs/introduction/quick-start/)

[Test validation policy](https://kyverno.io/docs/introduction/quick-start/#validate-resources)

```bash
# create policy to check if label 'team' exists on pod, if not fail
kubectl apply -f examples/validate-policy.yaml

# try now to create app without label, it will fail
kubectl create deployment nginx --image=nginx

# now create as required by policy
kubectl run nginx --image nginx --labels team=backend

kubectl get policyreport -o wide
kubectl describe policyreport
```

[Test mutate policy](https://kyverno.io/docs/introduction/quick-start/#mutate-resources)

```bash
# creaet policy to add label to pod
kubectl apply -f examples/mutate-policy.yaml

kubectl run redis --image redis
kubectl get pod redis --show-labels

kubectl run newredis --image redis -l team=alpha
# This time, you should see Kyverno did not add the team label with the value defined in the policy since one was already found on the Pod.
kubectl get pod redis --show-labels
```

[Test generate resource policy](https://kyverno.io/docs/introduction/quick-start/#validate-resources)

```bash
# create this Kubernetes Secret in your cluster which will simulate a real image pull secret.
kubectl -n default create secret docker-registry regcred \
  --docker-server=myinternalreg.corp.com \
  --docker-username=john.doe \
  --docker-password=Passw0rd123! \
  --docker-email=john.doe@corp.com

# create policy to clone secret to new namespace
kubectl apply -f examples/generate-policy.yaml

# create test ns
kubectl create ns testns
kubectl -n testns get secret
```

[Test cleanup policy](https://kyverno.io/docs/writing-policies/cleanup/)

TODO: `Error from server: error when creating "examples/cleanup-policy.yaml": admission webhook "kyverno-cleanup-controller.kyverno.svc" denied the request: cleanup controller has no permission to delete kind Deployment`

```bash
kubectl apply -f examples/cleanup-policy.yaml
```
