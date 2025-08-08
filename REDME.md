# Kyverno

[back](../README.md)

## [Install](https://kyverno.io/docs/installation/)

- By default, Kyverno is [configured with minimal permissions](https://kyverno.io/docs/installation/customization/#role-based-access-controls) and does not have access to security sensitive resources like Secrets. You can provide additional permissions using cluster role aggregation

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update
helm install kyverno kyverno/kyverno -n kyverno --create-namespace \
  --version 3.3.2

# via manifest
kubectl create -f https://github.com/kyverno/kyverno/releases/download/v1.13.0/install.yaml
```

- [Check notes for ArgoCD, EKS, AKS](https://kyverno.io/docs/installation/platform-notes/)
- [cutomization](https://kyverno.io/docs/installation/customization/#customizing-kyverno)
- [rbac](https://kyverno.io/docs/installation/customization/#role-based-access-controls)
- [ConfigMap Keys](https://kyverno.io/docs/installation/customization/#configmap-keys)

### [Pod Security Policices](https://kyverno.io/policies/pod-security/)

an optional chart containing the full set of Kyverno policies which implement the Kubernetes [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/).

```bash
helm install kyverno-policies kyverno/kyverno-policies -n kyverno \
  --version 3.3.0

# or
kustomize build https://github.com/kyverno/policies/pod-security | kubectl apply -f -
```

## [Policy and Rule](https://kyverno.io/docs/kyverno-policies/)

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: name-of-policy
spec:
  # Background controls if rules are applied to existing resources during a background scan
  background: true  # use 'false' when excluding subject, roles and clusterRoles
  rules:  # list of rules
  - name: name-of-rule
    match:
      any:  # any, all
        # Resource Filters
        - apiGroups:
          - ""
          apiVersions:
          - v1
          operations:
          - CREATE
          scope: '*'
          resources:  # resources, subjects, roles, clusterRoles
            kinds:
            - Pod # Group/*/Kind, Group/*/*, */Kind, *: networking.k8s.io/v1/NetworkPolicy, v1/NetworkPolicy, Service etc.
            # Keep in mind that when matching on all kinds (*) the policy you write must be applicable across all of them
            # namespaceSelector:  # label selector for ns, it will be AND logic, conflicts with namespaces
            #   matchLabels:
            #     kubernetes.io/metadata.name: defaults
              # # or instead of label use below format
              # matchExpressions:
              # - key: namespacekind
              #   operator: NotIn
              #   values:
              #   - platform
              #   - ci
            namespaces:  # select ns by name or wildcard (*) or single chaarcter (?)
            - prod
            - pro?
            - dev*
            # Services that begin with the text “prod-” OR have the name “staging”
            # selector:  # label selector for resource, enabling this will be AND, conflicts with names
            #   matchLabels:
            #     app: critical
            names:
            - prod
            - staging
            operations:  # optional, Defaults for validating: CONNECT, CREATE, UPDATE, DELETE and for mutating: CREATE, UPDATE.
            - CREATE
            annotations:
              backup: true
          # Optional users or service accounts to be matched
          # By combining multiple elements in the match statement, you can be more selective. Same way as NetworkPolicies
          # match.any[1] will match all Services being created by the dave user regardless of the name of the Service
          subjects:
          - kind: User
            name: kubernetes-admin
          # Optional clusterroles to be matched
          clusterRoles:
          - cluster-admin
    exclude:
      all:
        - resources:
            kinds:
            - Service
        # Since roles and clusterRoles are built internally by Kyverno from AdmissionReview contents,
        # rules which contain either of these must define `background: false` since the AdmissionReview payload
        # is not available in background mode. subjects are also not allowed in background mode as this information
        # is not available once a resource has been created.
        # The following example matches all resources with label app=critical excluding the resources created by ClusterRole cluster-admin OR by the user John.
        - clusterRoles:
          - cluster-admin
        - subjects:
          - kind: User
            name: John
    context:  # extratc information from manifest request
    - name: hostpathvolnames
      variable:
        jmesPath: request.object.spec.volumes[?hostPath].name
        default: []
    preconditions:  # if statement
      all:
      # Operatora
      - key: "{{ length(hostpathvolnames) }}"
        operator: GreaterThan
        value: 0
      - key: "{{ request.object.spec.type }}"
        operator: Equals
        value: NodePort
      - key: "{{request.object.spec.containers[0].resources.requests.memory}}"
        operator: LessThan
        value: 1Gi
      # Wildcard Matches
      - key: "{{request.object.spec.rules[0].host}}"
        operator: NotEquals
        value: "*.mycompany.com"
      # Matching requests from specific service accounts
      - key: "{{serviceAccountName}}"
        operator: AnyIn
        value:
        - build-default
        - build-base
      # Adding custom messages
      - key: "{{ request.object.data.food }}"
        operator: Equals
        value: cheese
        message: My favorite food is cheese.
      - key: "{{ request.object.data.day }}"
        operator: Equals
        value: monday
        message: You have a case of the Mondays.
    validate:  # validate, mutate, generate
      failureAction: Enforce  # Audit, Enforce
      failureActionOverrides:
        - action: Enforce     # Action to apply
          namespaces:       # List of affected namespaces
          - p1
        - action: Audit
          namespaces:
          - d?
          - e*
      message: "The label `app.kubernetes.io/name` is required."
      pattern:
        metadata:
          labels:
            app.kubernetes.io/name: "?*"
```

- [Policy Settings](https://kyverno.io/docs/writing-policies/policy-settings/) (`kubectl get crd policies.kyverno.io -o yaml | crd_spec`)
- [Selecting Resources](https://kyverno.io/docs/writing-policies/match-exclude/)
  - [Resource Filters](https://kyverno.io/docs/writing-policies/match-exclude/#resource-filters)
  - [Match statements](https://kyverno.io/docs/writing-policies/match-exclude/)
  - [Operations](https://kyverno.io/docs/introduction/admission-controllers/#limitations)
  - [Combining match and exclude](https://kyverno.io/docs/writing-policies/match-exclude/#combining-match-and-exclude)

## [Test](https://kyverno.io/docs/testing-policies/)

```bash
# Apply
# Performs a dry run on one or more policies for the given manifest(s)
# Executes mutate policies and shows mutated resource as an output
# result of apply should match redis-patched.yaml for etst command
kubectl kyverno apply examples/mutate-policy.yaml -r examples/redis.yaml [-v 5]

# Test
# tests policy from a git repo or local directory
# recursively looks for YAML files in a directory and executes tests
# kyverno test definition consists of test name, policies, resources and expected results.
kubectl kyverno test examples --detailed-results

# Validate [DEPRECATED]
# check if a policy is syntactically valid.
# can validate multiple policy resource description files or a folder containing policy resource description files.
kubectl kyverno validate examples/mutate-policy.yaml examples/validate-policy.yaml examples/

# Test JMESPath
$ echo '{"foo": "BAR"}' | kubectl kyverno jp 'to_lower(foo)'
"bar"

kubectl kyverno jp function
```

- `kubectl kyverno [apply|test|jp`: [apply](https://kyverno.io/docs/kyverno-cli/usage/apply/), [test](https://kyverno.io/docs/kyverno-cli/usage/test/) and [jp](https://kyverno.io/docs/kyverno-cli/usage/jp/)
- [How to use Kyverno CLI to validate k8s manifests?](https://sureshdsk.dev/how-to-use-kyverno-cli-to-validate-k8s-manifests)

## [Report](https://kyverno.io/docs/policy-reports/)

report generated only for `Audit` mode, because in `Enforce` mode we see result during apply

## .pre-commit-config.yaml

```yaml
repos:
  - repo: https://github.com/kyverno/pre-commit-hook
    rev: v1.0.0
    hooks:
      - id: kyverno-test
        args: ["kyverno-policies"]
      - id: kyverno-validate
        args: ["kyverno-policies"]
```

## [Quickstart demo example](./docs/demo.md)

## Additional info

What to look out for?

So far, the experience of using Kyverno has been quite smooth. However, there are a few considerations that you should keep in mind, such as:

Latency: Kyverno is a Kubernetes webhook. Adding each rule will have an impact on webhook latency. It’s strongly recommended to monitor the webhook’s latency metric such as:

- `apiserver_admission_webhook_admission_duration_seconds_bucket`
- `apiserver_admission_webhook_fail_open_count`
- `apiserver_admission_webhook_request_total`

The performance of Kyverno can impact latency and prevent the update of important objects such as Pods and Deployments. It’s also highly recommended to monitor the resource consumption of Kyverno’s pod to ensure there will be no OOMKilled or CPU throttling happening.

Enforcement mode: For each policy, you can select whether you want it to be Enforced or Audited. In audit mode, Kyverno will not reject any request but instead will produce a resource inside the cluster called ’admissionreport.kyverno.io’ and also ‘policyreport.kyverno.io’. These audit logs could stack up if you are not cleaning them properly, causing your ETCD to go into stale read mode.
Here are the upstream issues referencing this problem

https://github.com/kyverno/kyverno/issues/6462
https://github.com/kyverno/kyverno/issues/8974

## REFERENCE

- [Kyverno](https://kyverno.io/docs/introduction/)
- [Playground](https://playground.kyverno.io/)
- [Writing Policies](https://kyverno.io/docs/writing-policies/)
- [Top 10 most used Kyverno policies](https://nirmata.com/2023/01/26/top-10-most-used-policies-for-kyverno/)
- [Pod Security (Standards)](https://kyverno.io/docs/writing-policies/validate/#pod-security)
- [RBAC](https://kyverno.io/docs/security/#rbac) and [Customizing Permissions](https://kyverno.io/docs/installation/customization/#customizing-permissions)
- [Tips & Tricks](https://kyverno.io/docs/writing-policies/tips/)
- Example Policies
  - [github](https://github.com/kyverno/policies)
  - [docs](https://kyverno.io/policies/?policytypes=cleanUp)
