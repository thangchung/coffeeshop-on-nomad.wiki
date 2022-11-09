# .NET backend
- https://github.com/thangchung/coffeeshop-modular/wiki
- Issue cannot run .NET 7 on nomad - docker driver: 
  - https://github.com/dotnet/runtime/issues/76199 <= my issue submitted for .NET runtime team
  - https://github.com/dotnet/sdk/issues/24759 (not solved now)

# Consul Connect couldn't have multiple ports on one service.
- https://discuss.hashicorp.com/t/can-a-service-advertise-multiple-ports/28431/4
- https://discuss.hashicorp.com/t/is-there-a-way-to-have-nomad-bind-to-multiple-ports-for-http-and-https-side-by-side/18394
- `Consul Connect HTTP and gRPC checks are not yet supported.` => https://www.hashicorp.com/blog/consul-connect-integration-in-hashicorp-nomad
- https://github.com/hashicorp/consul/issues/5388
- https://github.com/hashicorp/consul/issues/1202
- https://github.com/hashicorp/consul/issues/5388
  - It can only work with Kubernetes => https://www.consul.io/docs/k8s/connect#kubernetes-pods-with-multiple-ports


# gRPC load balancer using Consul ([grpc-dns](https://github.com/grpc/grpc/blob/master/doc/naming.md)) ==> not work with grpc-dotnet - client load balancer :|
- Golang: https://hackernoon.com/how-to-use-consul-as-a-host-resolver-in-grpc
- Python: https://github.com/almaslennikov/consul-grpc-example/blob/master/name_resolver.py
- C#: might try this approach https://docs.microsoft.com/en-us/aspnet/core/grpc/loadbalancing?view=aspnetcore-6.0#dnsresolverfactory, but for Consul resolves as Java and Python do
  - https://pupli.net/2021/12/grpc-client-side-load-balancing-in-c/
- All types of gRPC load balancers: https://github.com/jtattermusch/grpc-loadbalancing-kubernetes-examples
  - https://github.com/wicharypawel/net-core-grpc-load-balance 
- https://stackoverflow.com/questions/59114004/consul-envoy-integration
- Articles:
  - https://medium.com/velotio-perspectives/a-practical-guide-to-hashicorp-consul-part-1-5ee778a7fcf4
  - MSA: https://tsh.io/blog/design-patterns-in-microservices-api-gateway-bff-and-more/
  - TCC, SAGA, XA, transaction messages: https://en.dtm.pub/guide/why.html
    - https://github.com/dapr/dapr/issues/4939
      - https://github.com/yedf2/dtm-dapr-sample
    - https://github.com/cgillum/durabletask-dapr

# Authentication on gateway
- https://www.angulararchitects.io/aktuelles/the-solution-easier-and-more-secure-with-authentication-gateways/
- https://oauth2-proxy.github.io/oauth2-proxy/docs/configuration/oauth_provider/
- 

# Nomad
- Traefix dashboard: https://traefik.io/blog/traefik-proxy-fully-integrates-with-hashicorp-nomad/
- Rewrite URL on Nomad: https://doc.traefik.io/traefik/migration/v1-to-v2/#strip-and-rewrite-path-prefixes