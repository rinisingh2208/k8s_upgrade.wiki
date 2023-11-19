Welcome to the k8s_upgrade wiki!

pseudo code for k8s upgrade is
current_version = execute_command("kubeadm version")

version_to_upgrade = user_input("Enter version to upgrade to")

current_version_without_security_patch_version = current_version.rsplit(".", 1)[0]

current_version_without_security_patch_version_in_number = int(current_version_without_security_patch_version.replace(".", ""))

while current_version != version_to_upgrade:
    list_of_version_available = execute_command("yum list --showduplicates kubeadm --disableexcludes=kubernetes | xargs -n3 | awk -F' ' '{print $3}' | grep ^current_version_without_security_patch_version")

    if version_to_upgrade in list_of_version_available:
        execute_command("yum install -y kubeadm-" + version_to_upgrade + " --disableexcludes=kubernetes")
        execute_command("kubeadm upgrade apply " + version_to_upgrade)
        execute_command("yum install -y kubelet-" + version_to_upgrade + "-0 kubectl-" + version_to_upgrade + "-0 --disableexcludes=kubernetes")
        
        current_version = execute_command("kubeadm version")
        current_version = format_version(current_version, version_to_upgrade)
    else:
        version_updated = list_of_version_available[-1]
        execute_command("yum install -y kubeadm-" + version_updated + " --disableexcludes=kubernetes")
        execute_command("yum install -y kubelet-" + version_updated + "-0 kubectl-" + version_updated + "-0 --disableexcludes=kubernetes")

        current_version_without_security_patch_version_in_number += 1
        current_version_without_security_patch_version = format_version_number(current_version_without_security_patch_version_in_number)

        current_version = current_version_without_security_patch_version + "0"

# Fetch master and worker node IPs
master_node_ips = execute_command("kubectl get nodes --selector='node-role.kubernetes.io/master' -o jsonpath='{.items[*].status.addresses[?(@.type==\"InternalIP\")].address}'")
worker_node_ips = execute_command("kubectl get nodes --selector='!node-role.kubernetes.io/master' -o jsonpath='{.items[*].status.addresses[?(@.type==\"InternalIP\")].address}'")
