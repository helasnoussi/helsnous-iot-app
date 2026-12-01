# helsnous-iot-app

Kubernetes manifests for part 3 of Inception-of-Things (42).
Argo CD watches the `manifests/` folder and deploys it in the `dev` namespace.

To change the app version, edit the image tag in `manifests/deployment.yaml`
(`wil42/playground:v1` or `v2`), then commit and push.
