[Authentication Server](Authentication-Server)

## Notas

> Premissas do servidor

* Só atende sob conexão segura (HTTPS)
* Nega qualquer requisição não autorizada
* Negocia com Tokens
* Tokens são distinguidos através de assinaturas
* Assinatura do token representa seu estágio e validade

# Resumo

Os fluxos determinam como o servidor deve reagir aos cenários possíveis e que estão bem definidos. Os mesmos são separados nas seguintes categorias.

## [Fluxos de Negociação](Authentication-Server---Fluxos-de-Negociacao)

Esses são os fluxos que determinam como as aplicações e usuários negociam sua autenticação.

## [Fluxos de Acesso a Recursos](Authentication-Server---Fluxos-de-Acesso-a-Recursos)

Esses são os fluxos que uma aplicação (que já negociou sua autenticação) acessa um recurso específico no próprio servidor de autenticação em seu nome e/ou em nome de um usuário.