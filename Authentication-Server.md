`Tipo:` Applicação Web

`Propósito:` Autenticar usuários a aplicações e controlar sessões dos mesmos

# Resumo

O servidor de autenticação é um serviço web disponível através de uma _API RESTful_, com o propósito de gerenciar sessões de, aplicativos e usuários previamente configurados em sua base interna. Além de validar/invalidar esses acessos e gerenciar o fluxo que garante a autenticidade dos mesmos.

## Atores

### App

Representa um aplicativo único dentro da cadeia de aplicativos gerenciados pelo servidor, em outros momentos chamados de _sistema_. Tem as informações básicas do aplicativo (nome, descrição, ícone, url, etc) e as definições de acesso (horários permitidos/negados, localidades permitidas/negadas, quantidade de requisições por minutos, etc).

Um __App__ tem uma chave única usada para identificar a aplicação, uma chave privada (Certificado Digital) que fica em poder do dono da aplicação, e uma chave pública (Certificado Digital) que é armazenada nesse servidor para troca de informações seguras com a chave privada.

```csharp
interface IApplication
{
    string Id {get; set;}
    string Name {get; set;}
    string Description {get; set;}
    X509Certificate PrivateKey {get; set;}
    X509Certificate PublicKey {get; set;}
}
```

### User

Representa um usuário único dentro da cadeia de usuários gerenciados pelo servidor. Tem as informações básicas do usuário (id, nome, e senhas para acesso) e as definições de acesso (horários permitidos/negados, localidades permitidas/negadas, quantidade de requisições por minutos, etc).

```csharp
interface IUser
{
    string Id {get; set;}
    SHA512 Password {get; set;}
}
```