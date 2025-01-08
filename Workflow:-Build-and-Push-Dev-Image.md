# GitHub Actions Workflow: Build and Push Dev Image

This GitHub Actions workflow is triggered by a push to the `dev` branch. It performs the following tasks:

1. Checks out the code.
2. Builds and pushes a Docker image to a specified container registry.
3. Updates a Kubernetes deployment with the newly built Docker image.

## Links
- Harbor Docker Registry: https://docker-registry.ebrains.eu/harbor/
- Rancher: https://rancher.tc.humanbrainproject.eu/


## Workflow YAML File

Place the following YAML code in `.github/workflows/build-and-push-dev-image.yml` in your repository:

```yaml
name: Build and Push Dev Image

on:
  push:
    branches: [ "dev" ]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Build and push Docker image to dev
        run: |
          echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin docker-registry.example.com
          docker build -t docker-registry.example.com/your-harbor-project-name/your-image-name:${{ github.sha }} .
          docker push docker-registry.example.com/your-harbor-project-name/your-image-name:${{ github.sha }}

      - name: Write kubeconfig to file
        run: |
          mkdir -p ${{ runner.temp }}/.kube
          echo "${{ secrets.KUBE_CONFIG }}" | base64 --decode > ${{ runner.temp }}/.kube/kubeconfig.yaml

      - name: Update Kubernetes deployment
        env: 
          KUBECONFIG: ${{ runner.temp }}/.kube/kubeconfig.yaml
        run: |
          kubectl set image deployment/your-deployment-name container-0=docker-registry.example.com/your-harbor-project-name/your-image-name:${{ github.sha }} --namespace=your-namespace
```

## Step-by-Step Configuration

### Docker Registry Setup:
- **DOCKER_USERNAME** and **DOCKER_PASSWORD** secrets should be set in the repository's GitHub secrets.
- Replace `docker-registry.example.com/your-harbor-project-name/your-image-name` with your Docker registry’s URL, project name, and desired image name.

**Note:** Make sure you have push access to the Harbor project you are pushing the image to.

### Kubernetes Setup:
- Add your [**kubeconfig file**](https://handbook.ebrains.eu/docs/technical-deep-dive/engineering/devops-practices/kubernetes/#how-tos) (encoded as Base64) as an Actions Secret in your GitHub repository using **KUBE_CONFIG** as the name for the secret. You can find the kubeconfig file (a yaml file) on the top right button menu when you are logged in to Rancher and have selected the cluster where your namespace is located:
![image](https://github.com/user-attachments/assets/ff2c52db-fd08-4ec4-9aba-b28c697ea027)


- Replace `your-deployment-name` and `your-namespace` with your Kubernetes deployment name and namespace.

## Setting Up Secrets

1. Go to **Settings** > **Secrets and variables** > **Actions**.
2. Add the following secrets:
   - **DOCKER_USERNAME**: Your Docker registry username.
   - **DOCKER_PASSWORD**: Your Docker registry password.
   - **KUBE_CONFIG**: Your Kubernetes configuration (Base64 encoded).

## Explanation of Workflow Steps

1. **Checkout code**:
   - Uses `actions/checkout@v2` to clone the repository.

2. **Build and push Docker image**:
   - Logs in to your Docker registry using stored secrets.
   - Builds the Docker image using the repository's current commit SHA as the image tag.
   - Pushes the image to the registry.

3. **Write kubeconfig to file**:
   - Decodes the Base64 **KUBE_CONFIG** and writes it to a temporary kubeconfig file.

4. **Update Kubernetes deployment**:
   - Uses `kubectl set image` to update the Kubernetes deployment with the new image tag.

---

This setup will allow the workflow to authenticate, build, and deploy updates automatically when changes are pushed to the `dev` branch. Ensure that your repository and Kubernetes cluster are properly configured to accept these updates.
