# Multi-Cloud GKE/EKS Quick Start

This walkthrough allows you installa a multi-cloud topology of Apigee Hybrid. The required infrastructure is provisioned. Clusters are provisioned. Hybrid runtime is installed.

![mc gke eks components](images/mc-gke-eks-component-diagram.png)

## Install Steps

?. Have a GCP project and an AWS project ready.

?. Open Cloud Shell of your GCP project.

?. Populate GCP project and os login username. 

This example is for Qwiklabs. Change for your project as appropriate.

```
export PROJECT=$(gcloud projects list|grep qwiklabs-gcp|awk '{print $1}')

export GCP_OS_USERNAME=$(gcloud config get-value account | awk -F@ '{print $1}' )
```



?. Populate AWS Credentials variables 

```
export AWS_ACCESS_KEY_ID=

export AWS_SECRET_ACCESS_KEY=

export AWS_REGION=us-east-1
```

?. Clone Ahr repo and define Ahr variables
```
export AHR_HOME=~/ahr

cd $AHR_HOME
git clone https://github.com/apigee/ahr.git
```

?. Define HYBRID_HOME
```
export HYBRID_HOME=~/apigee-hybrid-multicloud

mkdir -p $HYBRID_HOME

cp -R $AHR_HOME/examples-mc-gke-eks/. $HYBRID_HOME
```
?. Run install
```
cd $HYBRID_HOME
./install.sh
```

## Next Steps

?. Look around the $HYBRID_HOME directory. 

?. To init a session with your project variables
```
source $HYBRID_HOME/source.env
```

?. To find ip addresses of your jumpboxes, 
```
cd $HYBRID_HOME/gcp-aws-vpc-infra-tf
terraform output
```
?. You can also define environment values with IP addresses
```
source <(terraform output |awk '{printf( "export %s=%s\n", toupper($1), $3)}')

echo $AWS_JUMPBOX_IP

echo $GCP_JUMPBOX_IP
```

?. To log in into GCP jumpbox
```
ssh $GCP_OS_USERNAME@$GCP_JUMPBOX_IP -i ~/.ssh/id_gcp
```
?. To log in into AWS jumpbox
```
 ssh ec2-user@$AWS_JUMPBOX_IP -i ~/.ssh/id_aws
```


?. Your configuration files are related like here:
![mc config files](images/mc-gke-eks-config-files-diagram.png)



Right now there is no GTL in front of two cluster services. That is left as a homework for the reader.


?. For GKE cluster there is an external load balancer configured. To execute a request against a ping proxy deployed into the GKE hybrid instance
```
curl --cacert $RUNTIME_SSL_CERT https://$RUNTIME_HOST_ALIAS/ping -v --resolve "$RUNTIME_HOST_ALIAS:443:$RUNTIME_IP" --http1.1
```

?. For AWS cluster, there is an internal network load balancer configured. To execute a request to the ping proxy, login into your AWS jumpbox, then find a RUNTIME_IP value by pinging an FQDN of the internal nlb. By pinging it repeatably, you will discover all three IP addresses. Then define your helper environment variables and execute a curl command

```
export RUNTIME_HOST_ALIAS=
export RUNTIME_IP=10.9.4.19
 
 
curl -k https://$RUNTIME_HOST_ALIAS/ping -v --resolve "$RUNTIME_HOST_ALIAS:443:$RUNTIME_IP" --http1.1
```





