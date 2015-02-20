[Authentication Server](Authentication-Server)

## Notas

> Premissas do servidor

* Só atende sob conexão segura (HTTPS)
* Nega qualquer requisição não autorizada
* Negocia com Tokens
* Tokens são distinguidos através de assinaturas
* Assinatura do token representa seu estágio e validade

## Fluxos para acesso a recursos

### FLUXO.01 - Aplicação não identificada

Ocorre quando uma solicitação é feita sem as informações de identificação de uma aplicação

```
+---------+                    +------------+                    +---------+                    +----------+
| Request |                    | Middleware |                    | Service |                    | Resource |
+---------+                    +------------+                    +---------+                    +----------+
     ||                              ||                              \/                              \/
     ||--------------------------->> |\ Header X-ApplicationId       /\                              /\
     ||                              |/ Not Found!
     ||    Response 401/Unauthorized ||  
     || <- - - - - - - - - - - - - - ||
     \/                              \/
     /\                              /\
```

### FLUXO.02 - Aplicação inválida

Ocorre quando uma solicitação é feita com uma identificação de aplicação inválida

> __Nota__: Uma aplicação pode ser inválida por não estar cadastrada ou por estar
desativada, ou estar acessando em horário, ou de faixa de ip não permitida, etc.

```
+---------+                    +------------+                    +---------+                    +----------+
| Request |                    | Middleware |                    | Service |                    | Resource |
+---------+                    +------------+                    +---------+                    +----------+
     ||                              ||                              ||                              \/
     ||--------------------------->> |\ Header X-ApplicationId       ||                              /\
     ||                              |/ is present!                  ||
     ||                              ||                              ||
     ||                              || ApplicationId is valid?      ||
     ||                              || -------------------------->> ||
     ||                              ||   ApplicationId is not valid ||
     ||                              || <- - - - - - - - - - - - - - ||
     ||    Response 401/Unauthorized ||                              \/
     || <- - - - - - - - - - - - - - ||                              /\
     \/                              \/
     /\                              /\
```

### FLUXO.03 - Sessão não identificada

Ocorre quando uma solicitação é feita com uma identificação de aplicação válida, porém, sem uma identificação de sessão.

```
+---------+                    +------------+                    +---------+                    +----------+
| Request |                    | Middleware |                    | Service |                    | Resource |
+---------+                    +------------+                    +---------+                    +----------+
     ||                              ||                              ||                              \/
     ||--------------------------->> |\ Header X-ApplicationId       ||                              /\
     ||                              |/ is present!                  ||
     ||                              ||                              ||
     ||                              || ApplicationId is valid?      ||
     ||                              || -------------------------->> ||
     ||                              ||       ApplicationId is valid ||
     ||                              || <- - - - - - - - - - - - - - ||
     ||                              ||                              \/
     ||                              |\ Header X-AppSessionId        /\
     ||                              |/ Not Found!
     ||    Response 401/Unauthorized ||
     || <- - - - - - - - - - - - - - ||
     \/                              \/
     /\                              /\
```

### FLUXO.04 - Sessão inválida

Ocorre quando uma solicitação é feita com uma identificação de aplicação válida, porém, com uma identificação de sessão inválida.

> __Nota__: Uma sessão pode ser inválida por não ter sido iniciada ou por estar vencida, ou ter sido invalidada explicitamente por outro processo.

```
+---------+                    +------------+                    +---------+                    +----------+
| Request |                    | Middleware |                    | Service |                    | Resource |
+---------+                    +------------+                    +---------+                    +----------+
     ||                              ||                              ||                              \/
     ||--------------------------->> |\ Header X-ApplicationId       ||                              /\
     ||                              |/ is present!                  ||
     ||                              ||                              ||
     ||                              || ApplicationId is valid?      ||
     ||                              || -------------------------->> ||
     ||                              ||       ApplicationId is valid ||
     ||                              || <- - - - - - - - - - - - - - ||
     ||                              ||                              ||
     ||                              |\ Header X-AppSessionId        ||
     ||                              |/ is present!                  ||
     ||                              ||                              ||
     ||                              || AppSessionId is valid?       ||
     ||                              || -------------------------->> ||
     ||                              ||    AppSessionId is not valid ||
     ||                              || <- - - - - - - - - - - - - - ||
     ||   Response 401/Unauthorized  ||                              \/
     || <- - - - - - - - - - - - - - ||                              /\
     \/                              \/
     /\                              /\
```

### FLUXO.05 - Requisição válida

Ocorre quando uma solicitação atende aos pré-requisitos de identificação de aplicação e sessão válidas. Só assim os recursos são liberados.

```
+---------+                    +------------+                    +---------+                    +----------+
| Request |                    | Middleware |                    | Service |                    | Resource |
+---------+                    +------------+                    +---------+                    +----------+
     ||                              ||                              ||                              ||
     ||--------------------------->> |\ Header X-ApplicationId       ||                              ||
     ||                              |/ is present!                  ||                              ||
     ||                              ||                              ||                              ||
     ||                              || ApplicationId is valid?      ||                              ||
     ||                              || -------------------------->> ||                              ||
     ||                              ||       ApplicationId is valid ||                              ||
     ||                              || <- - - - - - - - - - - - - - ||                              ||
     ||                              ||                              ||                              ||
     ||                              |\ Header X-AppSessionId        ||                              ||
     ||                              |/ is present!                  ||                              ||
     ||                              ||                              ||                              ||
     ||                              || AppSessionId is valid?       ||                              ||
     ||                              || -------------------------->> ||                              ||
     ||                              ||        AppSessionId is valid ||                              ||
     ||                              || <- - - - - - - - - - - - - - ||                              ||
     ||                              ||                              \/                              ||
     ||                              ||                              /\                              ||
     ||                              || ==========================================(CREATE)========>> ||
     ||                              ||                                                              ||
     ||                              || Invoke Request                                               ||
     ||                              || ---------------------------------------------------------->> ||
     ||                              ||                                            Resource Response ||
     ||                              || <- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - ||
     ||              Response 2xx/OK ||                                                              \/
     || <- - - - - - - - - - - - - - ||                                                              /\
     \/                              \/
     /\                              /\
```