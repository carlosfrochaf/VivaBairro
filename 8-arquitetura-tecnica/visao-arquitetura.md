# Arquitetura do VivaBairro

Flutter/Dart no aplicativo Android e numa prévia web limitada para a feira, Fastify/TypeScript na API Node.js e PostgreSQL na persistência. Render executa a API e serve a prévia web. Neon fornece o PostgreSQL. O APK normal usa o banco da aplicação; a prévia da feira usa um banco separado para isolar os dados de apresentação. Ela demonstra fluxos selecionados e não tem paridade garantida com o APK. O estado da publicação está em [implantação](../docs/IMPLANTACAO.md).

## Componentes e comunicação

~~~mermaid
flowchart TB
  pessoa[Morador, moderador ou administrador]
  subgraph produto[VivaBairro]
    mobile[Flutter Android: interface e sessão]
    feira[Flutter Web: prévia da feira]
    api[Fastify no Render: regras e autorização]
    banco[(PostgreSQL no Neon: dados e imagens)]
    bancoFeira[(PostgreSQL Neon EXPOUNA: dados fictícios isolados)]
    pessoa -->|Interação com telas| mobile
    pessoa -->|Link ou QR code| feira
    mobile -->|HTTPS e token de sessão| api
    api -->|SQL com TLS| banco
    feira -->|HTTPS e token de visitante| api
    api -->|Conexão restrita no serviço EXPOUNA| bancoFeira
  end
  api -.->|Fila: configuração pendente| smtp[Provedor SMTP externo]
~~~

Setas contínuas representam os caminhos disponíveis; pontilhadas indicam integração pendente. O serviço da feira usa a mesma base de código da API, configurada para um PostgreSQL separado. A interface web é uma compilação própria em `api/fair-web`. Uma alteração no app Flutter não chega automaticamente à prévia: é preciso recompilar para Web e publicar os arquivos gerados. Alterações da API chegam pelo deploy do serviço no Render. Localmente, API e PostgreSQL rodam no computador. O emulador usa 10.0.2.2 para alcançar a API. A prévia permite demonstrar fluxos selecionados pelo navegador; o APK continua sendo a experiência nativa para Android.

## Responsabilidades e dados

O aplicativo orienta o preenchimento e apresenta estados de carregamento, erro e sucesso. A API repete validações, verifica autoria, município e bairro e executa transações. Senhas usam scrypt e sessões são registradas como hash no servidor. Neon fornece somente PostgreSQL; Better Auth/Neon Auth não é necessário.

O banco guarda contas, publicações, participações, respostas, denúncias, decisões, recursos e notificações. Um bloqueio transacional protege a última vaga contra inscrições simultâneas. Migrações versionadas em api/migrations/ são aplicadas antes de iniciar a API.

Fotos são validadas e redimensionadas, com metadados removidos, e ficam no PostgreSQL. Isso evita depender do disco temporário da hospedagem, mas requer planejamento de armazenamento para maior volume. Lembretes internos e fila de e-mail são processados enquanto a API está ativa. O plano gratuito não garante execução contínua.

## Integrações e limites

SMTP está preparado, sem provedor conectado. Push e IA externa não estão implementados no aplicativo; avisos funcionam manualmente. Não existe integração com sistemas internos de prefeitura. Validar representante municipal, retenção, limpeza de imagens abandonadas, backup e operação ainda exige decisões.

O diagrama representa o aplicativo Android, a prévia web da feira e seus serviços. As integrações pendentes permanecem identificadas para não sugerir funcionalidades disponíveis.
