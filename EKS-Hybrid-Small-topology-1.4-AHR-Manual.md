# AWS/EKS Hybrid Small topology 1.4

*WIP:* [ ] ETA, Mon 25 2021


 Prerequites:

* GCP project
* AWS project
  * Credentials:
    * AWS_ACCESS_KEY_ID
    * AWS_SECRET_ACCESS_KEY
    * export AWS_REGION=us-east-1
  * AWS Console credentials
  * 3-4 VMs with minimal spec:
    * t2.large (2 cores) 



## Set up AWS Project acccess from GCP CloudShell Console


### @GCP CloudShell: install aws utility

?. Install `aws` CLI 

https://docs.aws.amazon.com/eks/latest/userguide/getting-started-console.html#gs-console-install-awscli

```
curl -O https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip

unzip awscli-exe-linux-x86_64.zip

mkdir ~/bin

./aws/install -i ~/bin -b ~/bin
```

?. Add ~/bin to the PATH

Because GCP CloudShell contains following fragment:
```
# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/bin" ] ; then
    PATH="$HOME/bin:$PATH"
fi
```
in the ~/.profile file, after you create a `~/bin` directly, it is sufficient to open a new shell to add it to your PATH.

Alternatively, if you wish to stay in the same shell, execute
```
export PATH=~/bin:$PATH
```

?. Check aws functions correctly
```
aws --version

aws-cli/2.1.19 Python/3.7.3 Linux/5.4.49+ exe/x86_64.debian.10 prompt/off
```

?. Populate credentials and region environment variables as appropriate
See also: https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html

```
export AWS_ACCESS_KEY_ID=AKIAQOKOK....VFHP

export AWS_SECRET_ACCESS_KEY=uJRTPbJKj...QhgQKj4Fnl+wmX7kPO0G

export AWS_REGION=us-east-1
```
?. Configure AWS credentials 
```
mkdir ~/.aws
cat <<EOF > ~/.aws/credentials 

[default]
aws_access_key_id = $AWS_ACCESS_KEY_ID
aws_secret_access_key = $AWS_SECRET_ACCESS_KEY

region = $AWS_REGION
EOF
```

?. Test the connectivity to your AWS project
```
aws s3api list-buckets
```
You should see some healthy json output.

?. Install eksctl
```
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C ~/bin
```

?. Verify installation
```
eksctl version

0.36.0
```


?. Define HYBRID_HOME installaton folder
```
export HYBRID_HOME=~/apigee-hybrid-install
mkdir -p $HYBRID_HOME
```



### Create EKS cluster
https://docs.aws.amazon.com/eks/latest/userguide/getting-started-console.html#gs-console-install-awscli


?. Environement variables that describe a kubernetes cluster
```
export CLUSTER=hybrid-cluster
export CLUSTER_VERSION=1.17
```
?. Create EKS cluster using eksctl utility
```
eksctl create cluster \
 --name $CLUSTER \
 --version $CLUSTER_VERSION \
 --without-nodegroup
```
Output:
```
[ℹ]  eksctl version 0.36.0
[ℹ]  using region us-east-1
[ℹ]  setting availability zones to [us-east-1c us-east-1d]
[ℹ]  subnets for us-east-1c - public:192.168.0.0/19 private:192.168.64.0/19
[ℹ]  subnets for us-east-1d - public:192.168.32.0/19 private:192.168.96.0/19
[ℹ]  using Kubernetes version 1.17
[ℹ]  creating EKS cluster "hybrid-cluster" in "us-east-1" region with 
[ℹ]  if you encounter any issues, check CloudFormation console or try 'eksctl utils describe-stacks --region=us-east-1 --cluster=hybrid-cluster'
[ℹ]  CloudWatch logging will not be enabled for cluster "hybrid-cluster" in "us-east-1"
[ℹ]  you can enable it with 'eksctl utils update-cluster-logging --enable-types={SPECIFY-YOUR-LOG-TYPES-HERE (e.g. all)} --region=us-east-1 --cluster=hybrid-cluster'
[ℹ]  Kubernetes API endpoint access will use default of {publicAccess=true, privateAccess=false} for cluster "hybrid-cluster" in "us-east-1"
[ℹ]  2 sequential tasks: { create cluster control plane "hybrid-cluster", no tasks }
[ℹ]  building cluster stack "eksctl-hybrid-cluster-cluster"
[ℹ]  deploying stack "eksctl-hybrid-cluster-cluster"
[ℹ]  waiting for CloudFormation stack "eksctl-hybrid-cluster-cluster"
...
[ℹ]  waiting for the control plane availability...
[✔]  saved kubeconfig as "/home/student_02_e9a7a2320a49/.kube/config"
[ℹ]  no tasks
[✔]  all EKS cluster resources for "hybrid-cluster" have been created
[ℹ]  kubectl command should work with "/home/student_02_e9a7a2320a49/.kube/config", try 'kubectl get nodes'
[✔]  EKS cluster "hybrid-cluster" in "us-east-1" region is ready
```



?. Create cluster command puts $CLUSTER credentials into `~/.kube/config`, which means we can use kubectl right away
```
kubectl get po -A

NAMESPACE     NAME                       READY   STATUS    RESTARTS   AGE
kube-system   coredns-75b44cb5b4-2zwdx   0/1     Pending   0          4m42s
kube-system   coredns-75b44cb5b4-kztl6   0/1     Pending   0          4m42s
```


?. Check cluster creation details
```
eksctl utils describe-stacks --region=$AWS_REGION --cluster=$CLUSTER
```

?. Check cluster creation status
```
aws eks --region $AWS_REGION describe-cluster --name $CLUSTER --query "cluster.status"

"CREATING"
```

?. Verify cluster using AWS Console

![AWS Cluster is created](images/eks-cluster-created.png)

## AWS Node Group
https://eksctl.io/usage/managing-nodegroups/

?. Environment Variables
```
export EKS_NODE_GROUP=apigee-ng
```

?. Define ClusterConfig manifest

```
cat <<EOF > $HYBRID_HOME/aws-ng.yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: $CLUSTER
  region: $AWS_REGION

nodeGroups:
  - name: apigee-ng
    labels: { role: workers }
    instanceType: t2.large
    desiredCapacity: 3
    volumeSize: 10
    privateNetworking: true
EOF
```

?. Create apigee-ng node group
```
eksctl create nodegroup --config-file=$HYBRID_HOME/aws-ng.yaml
```
Output:
```
[ℹ]  eksctl version 0.36.0
[ℹ]  using region us-east-1
[ℹ]  will use version 1.17 for new nodegroup(s) based on control plane version
[ℹ]  nodegroup "apigee-ng" will use "ami-0a72fb454e7ae750d" [AmazonLinux2/1.17]
[ℹ]  1 nodegroup (apigee-ng) was included (based on the include/exclude rules)
[ℹ]  will create a CloudFormation stack for each of 1 nodegroups in cluster "hybrid-cluster"
[ℹ]  2 sequential tasks: { fix cluster compatibility, 1 task: { 1 task: { create nodegroup "apigee-ng" } } }
[ℹ]  checking cluster stack for missing resources
[ℹ]  cluster stack has all required resources
[ℹ]  building nodegroup stack "eksctl-hybrid-cluster-nodegroup-apigee-ng"
[ℹ]  --nodes-min=3 was set automatically for nodegroup apigee-ng
[ℹ]  --nodes-max=3 was set automatically for nodegroup apigee-ng
[ℹ]  deploying stack "eksctl-hybrid-cluster-nodegroup-apigee-ng"
[ℹ]  waiting for CloudFormation stack "eksctl-hybrid-cluster-nodegroup-apigee-ng"
...
[ℹ]  no tasks
[ℹ]  adding identity "arn:aws:iam::305157081258:role/eksctl-hybrid-cluster-nodegroup-a-NodeInstanceRole-VXJ2VSDBSQGR" to auth ConfigMap
[ℹ]  nodegroup "apigee-ng" has 0 node(s)
[ℹ]  waiting for at least 3 node(s) to become ready in "apigee-ng"
[ℹ]  nodegroup "apigee-ng" has 3 node(s)
[ℹ]  node "ip-192-168-120-223.ec2.internal" is ready
[ℹ]  node "ip-192-168-92-232.ec2.internal" is ready
[ℹ]  node "ip-192-168-93-233.ec2.internal" is ready
[✔]  created 1 nodegroup(s) in cluster "hybrid-cluster"
[✔]  created 0 managed nodegroup(s) in cluster "hybrid-cluster"
[ℹ]  checking security group configuration for all nodegroups
[ℹ]  all nodegroups have up-to-date configuration
```

