We have these best practices to become Lead Azure Engineer. https://learn.microsoft.com/en-us/azure/aks/best-practices.
There is a lot of information. We will focus on main things to implement in AKS.

#### Authentication

`RBAC` - Role base Access Control

We have three ways to authenticate to AKS:
- `Local accounts with Kubernetes RBAC` - we just connect to AKS getting the `.kubeconfig` file. Everyone connects with a shared certificate from the kubeconfig file, so there are no individual identities, no MFA, and no way to revoke one person's access. Permissions are set only with Kubernetes Roles and RoleBindings
- `Microsoft Entra ID authentication with Kubernetes RBAC` - we create Access Groups and Members and create role based Access control in AKS and in subscription. Each person logs in with their own Microsoft Entra account, so you get real identities, MFA, and per-person audit logs. Permissions are still set with Kubernetes RoleBindings inside the cluster, using Entra groups as subjects.
- `Microsoft Entra ID authentication with Azure RBAC` - Each person logs in with their own Entra account, and permissions are set as Azure role assignments (like "AKS RBAC Reader" or "Writer") instead of RoleBindings. All access is managed centrally in Azure through the portal, CLI, or Terraform.

##### Create user
- Go to `Microsoft Entra ID`
- `Manage`
- create user 

Now we can go to any resource -> Access Control (IAM) -> add role assignment -> add member there.

	But it is best practice to create groups and use it to IAM -> add users in it

##### Create group
 - Go to `Microsoft Entra ID`
- `Manage`
- assign owner of group and members
- create group 

##### main Terraform file change
In `azurerm_kubernetes_cluster` resource, we add following:
```
  azure_active_directory_role_based_access_control {
  # it corresponds to object ID of Cluster Admin group
    admin_group_object_ids = ["5629a8e0-b8ca-421c-8185-765b4de0cecb"]
  }
```

Now we can play around with create role assignments, logging in with different accounts and check the availability. For example, for Cluster Reader group members with read only permissions on both AKS cluster and Subscription, users can only see the general information, but yet does not have access to get into the resources of cluster itself. Also we can see there that now access is controlled by azure login. 

Now it requires `az login` and `kubelogin convert-kubeconfig -l azurecli`. 
Links:

202611301428

