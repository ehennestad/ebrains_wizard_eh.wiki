# Deploying on Rancher
The EBRAINS metadata wizard is deployed on Kubernetes using the Rancher management platform. EBRAINS documentation for working with Kubernetes and Rancher is available in the [EBRAINS Handbook](https://handbook.ebrains.eu/docs/technical-deep-dive/engineering/devops-practices/kubernetes/)

Within Rancher, the metadata wizard is located in the "curation-automation" project.

## Namespaces for the Metadata Wizard
There are two namespaces for the metadata wizard on rancher, one for production and one for development/feature testing:
- metadata-wizard
- metadata-wizard-dev

### To create a new deployment
- In the left side menu, got to **Workloads** -> **Deployments**
- On the page that opens, press the blue **Create** button in the upper right corner
- Select project, enter a name and an optional description
- in the **container-0** tab, select **General** and enter the docker registry URL for the docker image under **Image**
- in the **container-0** tab, select **General** and enter all the environment variables under **Environment Variables**. (See the [env template file](https://github.com/ehennestad/ebrains_wizard_eh/blob/dev/.env.template))
- in the **container-0** tab, select **Resources** and add 4096 under **Memory Reservation** and **Memory Limit**

### To create a new ingress (for accessing the app through the web / browser)
- Edit the **Deployment** (Workloads -> Deployments) and add a **NodePort** under Networking
  - todo: add more details
- In the left side menu, got to **Service Discovery** -> **Ingresses**
- On the page that opens, press the blue **Create** button in the upper right corner
- Add a url under **Request Host** and select the nodeport option corresponding to the deployment in the **Target Service** dropdown. The target service should have been created after adding the NodePort in the first step
- Update the **Default Backend** to also use the nodeport service

### To create a new certificate (needed for https://*, needed for login)
- Create a new **Certificate** under **`More Resources`** &#8594; **`Cert Manager`** &#8594; **`Certificates`**
- todo: add more details
