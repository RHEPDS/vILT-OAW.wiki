### What´s New in OpenShift 5 Video

+ https://www.youtube.com/watch?v=StFGncyGiCc&t=1340s

### Enable local Registry:

+ oc patch configs.imageregistry.operator.openshift.io cluster --type merge --patch '{"spec":{"managementState":"Managed"}}'

+ oc patch configs.imageregistry.operator.openshift.io cluster --type merge --patch '{"spec":{"storage":{"emptyDir":{}}}}'

### Delete KubeAdmin

+ oc delete secrets kubeadmin -n kube-system

### OpenShift Install-config creation Tool

+ https://github.com/alfbach/o-i-creation

### Link to whats new in OpenShift 5

+ https://www.redhat.com/en/whats-new-red-hat-openshift

### e_book about gitops

+ https://developers.redhat.com/e-books/getting-gitops-practical-platform-openshift-argo-cd-and-tekton

+ https://developers.redhat.com/e-books/path-gitops


