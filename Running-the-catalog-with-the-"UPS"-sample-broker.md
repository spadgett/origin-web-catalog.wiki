## Download oc

These instructions assume you have the `oc` command. You can download the client tools package for your platform for the v3.6.0-alpha.0 release here:

https://github.com/openshift/origin/releases/tag/v3.6.0-alpha.0

## Run cluster up

You can start a local OpenShift cluster by running `oc cluster up`.

```
$ oc cluster up --version=v3.6.0-alpha.0
```

Open https://127.0.0.1:8443/console in your browser to accept the certificate.

**NOTE:** If not running cluster up, or if cluster up does not report console URL https://127.0.0.1:8443/console, some of the URLs and values in the config files below will need to be changed for your environment.

## Add the service catalog template

Create a project for the service catalog and deploy the template.

```
$ oc new-project service-catalog
$ oc process -f https://gist.githubusercontent.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd/raw/518ffcd3139671f04aad9f21342f845c992f5543/gistfile1.txt | oc create -f -
```

Open https://apiserver-service-catalog.127.0.0.1.nip.io/ in your browser to verify the catalog is running and accept the certificate. It might take a little bit for the image to pull and the catalog to start. You can check status with

```
$ oc status
```

**NOTE:** If you don't accept the service catalog certificate, it can cause a redirect loop on login below.

You'll also need to give the service account additional authorities for now, which you need to do as `system:admin`.

```
$ oc login -u system:admin
$ oc adm policy add-cluster-role-to-user admin system:serviceaccount:service-catalog:default
```

When done, log back in as user `developer`.

```
$ oc login -u developer -p developer
```

## Run a local origin-web-console to talk to the broker

Currently, you'll need to run the web console in development mode to talk to the broker.

```
$ git clone https://github.com/openshift/origin-web-console.git
$ cd origin-web-console
```

Save the following config file in the `app` directory.

https://gist.github.com/spadgett/359f7cf71b46847006adf7084796734b

Then follow the [contributing](https://github.com/openshift/origin-web-console#contributing) instructions for setting up a development environment. (You should be able to skip the `ruby`, `gem install bundler`, and `go` steps.)

You can start the local console with the command

```
$ grunt serve
```

which should open a browser window.

## Run the origin-web-catalog app

The catalog work has not yet been integrated into the origin-web-console repository. You'll need to clone and run another repo to see it.

```
$ git clone https://github.com/openshift/origin-web-catalog.git
$ cd origin-web-catalog
```

Install the dependencies with `npm` and `bower`.

```
$ npm install
$ bower install
```

Add localhost:9001 to the list of whitelisted OAuth redirect URLs.

```
$ oc login -u system:admin
$ oc patch oauthclient/openshift-web-console -p '{"redirectURIs":["https://localhost:9001/"]}'
```

When done, log back in as user `developer`.

```
$ oc login -u developer -p developer
```

Copy the catalog [config.local.js](https://gist.github.com/spadgett/740027c0e38d8e3851e16f5d61130efb) to the `app` directory, then start the sample app.

```
$ npm run start
```

## Installing the UPS sample

To have real service classes show up in the catalog, you'll need a broker. A simple one is the UPS sample. Create a project for the sample.

```
$ oc new-project ups-broker
```

**TODO**: Make this a template.

Open the [web console](https://localhost:9000) and login as `developer:developer`. Open the ups-broker project. Click "Add to Project", then "Import YAML / JSON". Create the following file.

* https://gist.githubusercontent.com/spadgett/80f844c380b94e0adacfc614013bc774/raw/9e88765d93f5d435c1abc9fad2cda6dea4562ed9/ups-broker-deployment.yaml

When done, click "Continue to overview." Then do the same for the other two files.

* https://gist.githubusercontent.com/spadgett/80f844c380b94e0adacfc614013bc774/raw/9e88765d93f5d435c1abc9fad2cda6dea4562ed9/ups-broker-service.yaml
* https://gist.githubusercontent.com/spadgett/80f844c380b94e0adacfc614013bc774/raw/9e88765d93f5d435c1abc9fad2cda6dea4562ed9/ups-broker-broker.yaml

Once done, the service catalog should find and load the UPS broker. You should see user-provided-service under "All" in the catalog app. Create a project to provision it to.

```
$ oc new-project ups-test
```

Then you should be able to find ups-provided-service in your running [catalog app](https://localhost:9001) and follow the wizard steps to provision it to the ups-test project.