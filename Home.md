# gRPC load balancer using Consul ([grpc-dns](https://github.com/grpc/grpc/blob/master/doc/naming.md))
- Golang: https://hackernoon.com/how-to-use-consul-as-a-host-resolver-in-grpc
- Python: https://github.com/almaslennikov/consul-grpc-example/blob/master/name_resolver.py
- C#: might try this approach https://docs.microsoft.com/en-us/aspnet/core/grpc/loadbalancing?view=aspnetcore-6.0#dnsresolverfactory, but for Consul resolves like Java and Python do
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
