[Authentication Server](Authentication-Server)

## Fluxos

### Premissas do servidor

* Nega qualquer requisição não autorizada
* Negocia com Tokens
* Tokens são distinguidos através de assinaturas
* Assinatura do token representa seu estágio e validade

### Aplicação não identificada

Ocorre quando uma solicitação é feita sem as informações de identificação de uma aplicação

```
+---------+                    +------------+                    +---------+
| Request |                    | Middleware |                    | Service |
+---------+                    +------------+                    +---------+
     ||                              ||                               \/
     ||--------------------------->> ||  Header X-ApplicationId       /\
     ||                              ||  Not Found!
     ||   Response 401/Unauthorized  ||  
     || <- - - - - - - - - - - - - - ||
     \/                              \/
     /\                              /\
```

### Aplicação inválida

Ocorre quando uma solicitação é feita com uma identificação de aplicação inválida

> __Nota__: Uma aplicação pode ser inválida por não estar cadastrada ou por estar
desativada, ou estar acessando em horário, ou de faixa de ip não permitida, etc.

```
+---------+                    +------------+                    +---------+
| Request |                    | Middleware |                    | Service |
+---------+                    +------------+                    +---------+
     ||                              ||                              ||
     ||--------------------------->> ||  Header X-ApplicationId      ||
     ||                              ||  is present!                 ||
     ||                              ||                              ||
     ||                              ||  ApplicationId is valid?     ||
     ||                              || -------------------------->> ||
     ||                              ||  ApplicationId is not valid  ||
     ||                              || <- - - - - - - - - - - - - - ||
     ||   Response 401/Unauthorized  ||                              \/
     || <- - - - - - - - - - - - - - ||                              /\
     \/                              \/
     /\                              /\
```









