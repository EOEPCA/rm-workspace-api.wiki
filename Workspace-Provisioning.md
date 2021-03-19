A User Workspace provides a service to users through which they can organize data/processing-services that are of current interest to them, they are currently working on, and to organize results of processing executed, Research Objects, etc.

The individual EOEPCA building blocks enable different deployment scenarios supporting different conceptual models:

![Workspace vs User](https://github.com/EOEPCA/rm-workspace-api/blob/master/images/workspace_vs_user.png)

To support such flexibility neither the Resource Management nor the Processing & Chaining (with its ADES component) building block make assumptions on user ↔ workspace assignments and keep this out of their domain by offering an API to provision and manage workspaces.

EOEPCA building blocks also strive to be applicable to different deployment scenarios and cloud provider capabilities by defining a common overall workflows and only abstracting the cloud platform specifics, i.e. the instantiation of the concretely available object storage solution in the case of the workflow provisioning:

- user specific data access and cataloguing components are provisioned in a unified way using dynamic (on demand) Kubernetes Deployments for each individual user

- the provisioning of user storage (i.e. an S3 object storage bucket) is modelled as a long running (asynchronous) process:

  1) state the need for the creation of this cloud resource via the workspace API - this is achieved in a generic way using a special Kubernetes Custom Resource Definition (CRD) representing such a claim (see Bucket Claim)

  2) wait for fullfillment of this need, i.e. the availability of user storage and access credentials exposed on the workspace API - this is achieved by watching for the creation of a Kubernetes Secret providing these details

- the concrete implementation of the fullfillment logic is fully pluggable - an example implementation demonstrating a fully automated solution for CreoDias/Openstack is provided as well (see [bucket-operator](https://github.com/EOEPCA/rm-bucket-operator))

note: it is also possible to not automate the fullfillment and just manually

  1) check the Kubernetes cluster for a Bucket Claim

  2) create object storage via platform tooling (i.e. use a  CLI, Terraform,... to create a bucket for a user)

  3) create a Kubernetes Secret with access details which can be picked up by the workspace APU (see step 2 above)