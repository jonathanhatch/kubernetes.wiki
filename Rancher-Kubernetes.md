# Rancher Kubernetes Deployment Notes 
This is for deploying Rancher Kubernetes across a network of fresh nodes.

1. **Rancher Server:** docker run -d --restart=unless-stopped -p 80:80 -p 443:443 -v /opt/rancher:/var/lib/rancher rancher/rancher:latest