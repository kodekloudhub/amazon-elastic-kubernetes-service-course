# Deploy loadbalancer support

This guide assumes you are still in the `eks` directory having completed running terraform and joining cluster nodes.

Now we will install the AWS LoadBalancer provider, which automatically provisions an Application Load Balancer in front of `Ingress` resources or a Network Load Balancer in front of a `Service` of type `LoadBalancer`.

Ensure you already deployed `cert-manager`. See towards the end of the [Join Nodes](./nodes.md) page if you did not.

## Install controller

1. Tag all the subnets with the labels required for the loadbalancer controller to identify them as subnets that a loadbalancer's public endpoints can be bound to. Run the following command:

    ```bash
    ../resources/loadbalancer/tag-subnets.sh
    ```


1. Install an `IngressClass` resource that must be referred in any `Ingress` resource which notifies the load balancer controller to wire up an ALB.

    ```bash
    kubectl apply -f ../resources/loadbalancer/ingress-class.yaml
    ```

1. Install load balancer controller

    ```bash
     kubectl apply -f ../resources/loadbalancer/loadbalancer_v2_7_2_full.yaml
    ```

    Wait for the `aws-loadbalancer-controller` pod in the `kube-system` namespace to be running.

    The controller's WAF and Shield integrations are disabled in this manifest (`--enable-waf=false`, `--enable-wafv2=false`, `--enable-shield=false`), because the KodeKloud playground does not permit those APIs. Without this, the controller cannot create any loadbalancer.

## Install a test application

Now we will install the 2048 game, which will be served publicly by an ALB.

This is based on the AWS "2048 game" example. The image used in that example has been removed from its registry, and the copies of it remaining on Docker Hub are not trustworthy, so this manifest uses an image built from [fireflycons/2048](https://github.com/fireflycons/2048).

1. Install the game manifest

    ```bash
    kubectl apply -f ../resources/loadbalancer/2048-full.yaml
    ```

1. Go to the [loadbalancers view](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#LoadBalancers:) in the console and wait for the `State` of the new loadbalancer to be `Active`, then copy its DNS name. You can also get the DNS name with

    ```bash
    kubectl get ingress -n game-2048 ingress-2048
    ```

    The DNS name looks similar to this

    ```
    k8s-game2048-ingress2-46dbc758ae-1259289732.us-east-1.elb.amazonaws.com
    ```

1. Put `http://` in front of this and then paste into your browser. The game should come up. It may take a minute or two after the loadbalancer becomes `Active` before the page loads.

Note that the 2048 game deploys a `NodePort` service, *not* a `LoadBalancer` one and uses an `Ingress` resource to indicate that an ALB is required. The Application Load Balancer *is* the ingress controller, thus there is no separate ingress controller workload (like `ingress-nginx`) as it isn't necessary. The ingress logic is done inside the ALB via listeners and target groups. Because the `Ingress` uses the annotation `alb.ingress.kubernetes.io/target-type: ip`, the ALB's target group contains the pod IPs directly, and traffic goes straight to the pods without passing through the node port.
