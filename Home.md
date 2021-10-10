## Certs

`dotnet dev-certs https -ep D:\Repos\Certs\https\CoffeeAPI.pfx -p ***********`

`dotnet dev-certs https -ep D:\Repos\Certs\https\TeaAPI.pfx -p ***********`

`dotnet dev-certs https --trust`

`PS TeaAPI> dotnet user-secrets set "Kestrel:Certificates:Development:Password" "***********"`

`PS CoffeAPI> dotnet user-secrets set "Kestrel:Certificates:Development:Password" "***********"`

Secrets are stored in: C:\Users\{User}\AppData\Roaming\Microsoft\UserSecrets

## Envoy Proxy

https://www.envoyproxy.io

`\Envoy> docker build -t envoygateway .`

`\Envoy> docker run -p 9901:9901 -p 10000:10000 10001:10001 envoygateway`

## PoC Architecture




