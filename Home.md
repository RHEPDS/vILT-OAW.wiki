#### Shutdown OCP Cluster

1.) renew certificate

+ oc -n openshift-kube-apiserver-operator get secret kube-apiserver-to-kubelet-signer -o jsonpath='{.metadata.annotations.auth\.openshift\.io/certificate-not-after}'

Then :

+ for node in $(./oc get nodes -o jsonpath='{.items[*].metadata.name}'); do ./oc debug node/${node} -- chroot /host shutdown -h 1; done 
  
--insecure-skip-tls-verify=true


### Enable local Registry:

+ oc patch configs.imageregistry.operator.openshift.io cluster --type merge --patch '{"spec":{"managementState":"Managed"}}'

+ oc patch configs.imageregistry.operator.openshift.io cluster --type merge --patch '{"spec":{"storage":{"emptyDir":{}}}}'

### Delete KubeAdmin

+ oc delete secrets kubeadmin -n kube-system

### OpenShift Install-config creation Tool

+ https://github.com/alfbach/o-i-creation


