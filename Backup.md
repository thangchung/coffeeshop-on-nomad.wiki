- If you want to map with a real host name (e.g. `nomadvn.eastus.cloudapp.azure.com`) then do this on `counter-api.nomad.hcl` and `tags` component

```
"traefik.http.routers.counterapi.rule=Host(`nomadvn.eastus.cloudapp.azure.com`) && PathPrefix(`/counter-api`)"
```