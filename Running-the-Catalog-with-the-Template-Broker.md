# NOTE: cluster up now has built in support for enabling the service catalog and template broker!

Build the latest `oc`, then run

```
$ oc cluster up --service-catalog=true --version=latest
```

Run the policy command it prints out to enable the template broker, but read the WARNING also.

# Old Instructions Below (No Longer Necessary)

## Build and run origin

You'll need to run with latest `origin/master` to have the template broker. These instructions assume you're using `oc cluster up`.
```
$ oc cluster up --version=latest --host-config-dir=$HOME/openshift.local.config --host-data-dir=$HOME/openshift.local.etcd
```

## Edit master-config.yaml and cluster roles

Cluster down to edit the config.

```
$ oc cluster down
$ vim ~/openshift.local.config/master/master-config.yaml
```

Edit the templateServiceBrokerConfig to be:

```yaml
templateServiceBrokerConfig:
  templateNamespaces:
  - openshift
```

Save the file, then cluster up. Don't forget to add `--use-existing-config`.

```
$ oc cluster up --version=latest --use-existing-config --host-config-dir=$HOME/openshift.local.config --host-data-dir=$HOME/openshift.local.etcd
```

### **TEMPORARY HACK: DO NOT DO THIS ON ANY REAL CLUSTER!**

Allow `system:anonymous` access to the template broker.

```
$ oc login -u system:admin
$ oc adm policy reconcile-cluster-roles --confirm
$ oc adm policy add-cluster-role-to-user system:openshift:templateservicebroker-client system:anonymous
```

## Run the service catalog

Create a project for the catalog.

```
$ oc login -u developer -p developer
$ oc new-project service-catalog
```

Instantiate the [service catalog template](https://gist.github.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd).

When the deployment completes, check that it is running at https://apiserver-service-catalog.127.0.0.1.nip.io/  

**NOTE:** If you don't accept the service catalog certificate, it can cause a redirect loop on login below.

You'll also need to give the service account additional authorities for now, which you need to do as `system:admin`.

```
$ oc login -u system:admin
$ oc adm policy add-cluster-role-to-user admin system:serviceaccount:service-catalog:default
```

## Add the template broker to the catalog

You'll need to use `kubectl` or a development web console to add the broker to the catalog. The broker YAML is here:

https://gist.github.com/spadgett/5706a3bf284a24775c4b4f35f91b1dcc

### Using kubectl

**TODO: provide specific instructions**

If you use `kubectl`, refer to the [service catalog API server walkthrough](https://github.com/kubernetes-incubator/service-catalog/blob/master/docs/v1/api-server-walkthrough.md) for setting it up.
### Using the web console

If you have a web console development environment, you can add the service catalog as an additional server to `OPENSHIFT_CONFIG` in `config.local.js`.

```js
  additionalServers: [{
    protocol: "https",
    hostPort: "apiserver-service-catalog.127.0.0.1.nip.io",
    prefix: "/apis"
  }]
```

Then use Add to Project -> Import YAML to add the broker.

## Build and run origin-web-catalog

Install Node and Bower if you don't have them (see the console [README](https://github.com/openshift/origin-web-console#contributing) for instructions). Then clone the catalog repository.

```
$ cd /path/to/clone/to
$ git clone https://github.com/openshift/origin-web-catalog.git
$ cd origin-web-catalog
```

Follow the catalog [quick start](https://github.com/openshift/origin-web-catalog#quick-start) to build the catalog.

Save the following file to `app/config.local.js`. You will need to edit the config for your environment if you aren't using `cluster up`.

https://gist.github.com/spadgett/740027c0e38d8e3851e16f5d61130efb

Run the catalog.

```
$ npm run start
```

Open https://localhost:9001 then login as developer:developer. You should see the OpenShift templates and image streams loaded in the catalog services.