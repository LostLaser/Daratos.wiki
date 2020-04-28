### Create the load balancer for your deployment
1. `kubectl expose deployment <deployment name> --target-port=8080 --type=LoadBalancer`

### Create an ingress based off of the load balancer in GCP
1. In Google Kubernetes Engine, go to services and ingresses. You should see your recently created load balancer.
1. Select the check box next to the load balancer in the table.
1. Select "Create Ingress" at the top of the window.
1. Change the Ingress type to load balancing.
1. Add your deployment as the backend service in host and path rules.
1. Change the protocol in frontend configuration to HTTPS.
1. Create a new certificate based on the domain name for the application (www.daratos.app in this case)
1. Create the Ingress.