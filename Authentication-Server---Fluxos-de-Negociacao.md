Somente __Aplicações__ (veja [Atores](Authentication-Server-Atores)) podem requisitar no servidor de autenticação. É esperado que a mesma já esteja cadastrada no servidor e já possui suas chaves de acesso.

Com os dados em mãos, uma aplicação deve iniciar uma __Sessão__ junto ao servidor, para só então, acessar os recursos do mesmo.

A própria __Sessão__ é um recurso do servidor, porém é um recurso especial porque não requer uma sessão previamente existente para ser acessado em determinadas operações (na criação para ser mais preciso), isso deixaria o recurso sempre inacessível se fosse o caso.

Seguem os principais fluxos abaixo:

### FLUXO.N1 - Criar sessão

Uma aplicação deseja acessar recursos do servidor, e pra isso solicita uma nova sessão vinculada a suas credenciais pré-cadastradas.

```
+-------------+                 +------------+                    +---------+                    +----------+
| Application |                 | Middleware |                    | Service |                    | Resource |
+-------------+                 +------------+                    +---------+                    +----------+
      || Request[/session]            ||                              ||                              ||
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