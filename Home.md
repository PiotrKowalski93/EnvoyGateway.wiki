## Certs

`dotnet dev-certs https -ep D:\Repos\Certs\https\CoffeeAPI.pfx -p ***********`

`dotnet dev-certs https -ep D:\Repos\Certs\https\TeaAPI.pfx -p ***********`

`dotnet dev-certs https --trust`

`PS TeaAPI> dotnet user-secrets set "Kestrel:Certificates:Development:Password" "***********"`

`PS CoffeAPI> dotnet user-secrets set "Kestrel:Certificates:Development:Password" "***********"`

Secrets are stored in: C:\Users\{User}\AppData\Roaming\Microsoft\UserSecrets

## Envoy Proxy

https://www.envoyproxy.io