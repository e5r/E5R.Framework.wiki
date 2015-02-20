`Tipo:` Biblioteca

`Propósito:` Implementar os algorítimos básicos para prover o mecanismo de autenticação e autorização entre aplicações

# Resumo

E5R.Framework.Security.Auth é o componente que gerencia a autenticação e autorização em um aplicativo ASP.NET/5.

## Ideia

> **A ideia é simples**: Permitir codificar de forma simples o controle de acesso a funcionalidades em um programa.

Aqui será descrita somente a parte de codificação do produto final para demonstrar a simplicidade que fica disponível ao programador.
Mas será necessário ainda as peças auxiliares, que são o servidor de autenticação, autorização e o ambiente do desenvolvedor que irá cadastrar seu software com as funcionalidades que serão atribuídas ao sistemas, roles, papéis, usuários e funcionalidades; além de uma ferramenta que permite vasculhar o código ASPNET para definir quais as funcionalidades usadas no projeto de forma que não seja necessário entrada manual, que causariam inconformidades em vista de um erro humano.

## A configuração ficaria assim:

### Startup.cs
```cs
using E5R.Framework.Security.Auth;
using Microsoft.AspNet.Builder;
using Microsoft.Framework.DependencyInjection;

public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddMvc();
        services.AddE5RAuth();
        services.ConfigureE5RAuth();
    }

    public void Configure(IApplicationBuilder app)
    {
        app.UseErrorPage();
        app.UseMvc();
    }
}
```

### HomeController.cs
```cs
using E5R.Framework.Security.Auth;
using Microsoft.AspNet.Mvc;

namespace E5R.Framework.Security.Auth.Web.Controllers
{
    public class HomeController : Controller
    {
        [Public]
        public IActionResult Index()
        {
            return View();
        }

        public string Nothing()
        {
            return "Nothing";
        }

        [Protected]
        public string ProtectedPage()
        {
            return "ProtectedPage";
        }

        [Private(requiredPermissions: new[] {
           "namespace.sample.permission0",
           "namespace.sample.permission1"
         })]
        public string PrivatePage()
        {
            return "PrivatePage";
        }

        [Private(new[] { "permission1", "permission5", "permission3"})]
        public string PrivatePageAllowed()
        {
            return "PrivatePageAllowed";
        }
    }
}
```

## Links úteis:

https://github.com/aspnet/Mvc/blob/dev/src/Microsoft.AspNet.Mvc.Core/MvcRouteHandler.cs#L44
