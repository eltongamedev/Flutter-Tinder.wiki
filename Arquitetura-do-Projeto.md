# Arquitetura do Projeto

Este diagrama ilustra o fluxo de autenticação com o Google no aplicativo.

Abaixo está o link para o diagrama de arquitetura:

[Veja o Diagrama de Arquitetura no Lucidchart](https://lucid.app/lucidchart/1b3a2527-2f32-4e1f-aa13-b97b92b88a52/edit?viewport_loc=-497%2C-1453%2C1636%2C1027%2C0_0&invitationId=inv_ff804192-f6ea-4d8f-ad8e-77ef83f08c27)

## Explicação

1. **Usuário clica no botão de login com o Google.**
2. O `LoginViewModel` chama o serviço `GoogleAuthService`.
3. O serviço `GoogleAuthService` usa o método `signInWithGoogle()` para autenticar o usuário via Firebase.
4. O `UserModel` é retornado, e o usuário é logado no sistema.
