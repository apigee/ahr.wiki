## To install small, single-zone topology and asm-gcp, using profiles

A sample config file for 1.5.1 hybrid installation that is used in this walkthrough is located here: https://github.com/apigee/ahr/blob/main/examples/hybrid-sz-s-1.5.sh.


1. Get ahr sources and set up AHR_HOME and PATH for ahr bin/ directory
```
cd ~
git clone https://github.com/apigee/ahr.git

export AHR_HOME=~/ahr
export PATH=$AHR_HOME/bin:$PATH
```
2. [OPTIONAL: SKIP WHEN NOT SURE IF YOU NEED IT] If you want override an installation platform, default region and zone for a cluster location, as well as ASM version, define appropriate variable.

> NOTE: Don't forget to either incorporate those values in the $HYBRID_ENV or re-apply them at the beginning of every new session.
```
export PLATFORM=${PLATFORM:-linux}  # linux | osx | win

export REGION=us-central1
export ZONE=us-central1-f

# export ASM_VERSION=1.6.11-asm.1
export ASM_VERSION=1.7.3-asm.6

```

3. Set up PROJECT environment variable. 
> NOTE: Depending on which console session you're running and how, you may use different ways to set it up.
> `$GOOGLE_CLOUD_PROJECT` is populated when you open Terminal inside GCP Console window.
> Fro Qwiklabs project, you can use:
> ```
> export PROJECT=$(gcloud projects list --filter='project_id~qwiklabs-gcp' --format=value'(project_id)')
> gcloud config set project $PROJECT
> ```

```
export PROJECT=$(gcloud config get-value project)
echo $PROJECT
```

4. Configure Apigee Hybrid Version we want to install.

As per [Hybrid release notes](https://cloud.google.com/apigee/docs/release/notes/apigee-release-notes#apigee-hybrid-releases), there are minor.major and patch versions of the Hybrid versions. To set up a specific version, you need to configure a HYBRID_VERSION environment variable. This value will be persisted in the HYBRID_ENV source-able shell file. 

This variable is optional. If you don't specify it, the `ahr-runtime-ctl install-profile` values will be used.

You can if you wish override HYBRID_HOME variable which is a directory where all install artefacts are create. If you don't, the default will be used, which is ~/apigee-hybrid-install

```
export HYBRID_VERSION=1.5.1
```


5. Install a hybrid profile `small`

__NOTE:__ A default behaviour of install-profile subcommand is to display installation options and ask for confirmation.  To suppress the dialog, use `--quiet` option.

```
ahr-runtime-ctl install-profile small asm-gcp
```

## To reset environment in a new session
```
source ~/apigee-hybrid-install/source.env
```

This is a 'shortcut' for:

```
export AHR_HOME=~/ahr
export PATH=$AHR_HOME/bin:$PATH

source $AHR_HOME/bin/ahr-completion.bash

export PROJECT=$(gcloud config get-value project)
export HYBRID_HOME=~/apigee-hybrid-install
export HYBRID_ENV=$HYBRID_HOME/hybrid-1.5.0.env
source $HYBRID_ENV

source <(kubectl completion bash)

export ASM_HOME=$HYBRID_HOME/istio-$ASM_VERSION
export PATH=$ASM_HOME/bin:$PATH

source $ASM_HOME/tools/istioctl.bash

export APIGEECTL_HOME=$HYBRID_HOME/$(tar tf $HYBRID_HOME/$APIGEECTL_TARBALL | grep VERSION.txt | cut -d "/" -f 1)
export PATH=$APIGEECTL_HOME:$PATH
```



## To create a proxy

```
export PROJECT=$(gcloud config get-value project)
export HYBRID_HOME=~/apigee-hybrid-install
export HYBRID_ENV=$HYBRID_HOME/hybrid-1.5.0.env
source $HYBRID_ENV
$AHR_HOME/proxies/deploy.sh
```


## To execute a test request

?. If in a new session, to repopulate environment variables, execute
```
export PROJECT=$(gcloud config get-value project)
export HYBRID_HOME=~/apigee-hybrid-install
export HYBRID_ENV=$HYBRID_HOME/hybrid-1.5.0.env
source $HYBRID_ENV
```

?. Run curl
```
curl --cacert $RUNTIME_SSL_CERT https://$RUNTIME_HOST_ALIAS/ping -v --resolve "$RUNTIME_HOST_ALIAS:443:$RUNTIME_IP" --http1.1
```


?. To remove hybrid installation
```
ahr-runtime-ctl apigeectl delete -f $RUNTIME_CONFIG --all
```