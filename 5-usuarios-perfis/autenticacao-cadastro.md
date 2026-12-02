# Cadastro Enxuto e Autenticação

O **VivaBairro** adota uma política de coleta mínima de dados (*Data Minimization*), facilitando a adesão da comunidade e reduzindo superfícies de risco.

---

## Campos Mínimos de Cadastro

Para criar uma conta, são solicitados estritamente:

1. **E-mail:** Identificador de login e canal previsto para recuperação. O envio externo depende de um provedor ainda não conectado.
2. **Senha:** Armazenada com hash usando scrypt.
3. **Nome de Exibição / Apelido:** O nome público com o qual o usuário deseja ser identificado na comunidade (pode ser diferente do nome civil).

---

## Autenticação e Sessão

* **Sessões:** Tokens aleatórios com expiração. O servidor armazena o hash do token, e o aplicativo mantém a sessão no armazenamento seguro do dispositivo.
* **Recuperação de Senha:** Existe fluxo técnico com token temporário de uso único. A entrega real do código depende de configurar um serviço de e-mail. A caixa de demonstração local não envia mensagens externas.

## Atualização da implementação — 08/11/2026

Cadastro e sessão estão implementados na API, com senhas scrypt, tokens de sessão armazenados como hash e revogação. Troca de senha, código de recuperação e confirmação de e-mail têm fluxo técnico. Entrega real por e-mail exige provedor; a caixa fictícia atende somente contas locais permitidas. Não usamos JWT, cookies de refresh token nem Neon Auth.
