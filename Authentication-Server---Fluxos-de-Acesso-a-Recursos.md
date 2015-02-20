### FLUXO.R1 - Aplicação não identificada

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

### FLUXO.R2 - Aplicação inválida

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

### FLUXO.R3 - Sessão não identificada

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

### FLUXO.R4 - Sessão inválida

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

### FLUXO.R5 - Requisição válida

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
     ||                              || Invoke Resource                                              ||
     ||                              || ---------------------------------------------------------->> ||
     ||                              ||                                            Resource Response ||
     ||                              || <- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - ||
     ||              Response 2xx/OK ||                                                              \/
     || <- - - - - - - - - - - - - - ||                                                              /\
     \/                              \/
     /\                              /\
```