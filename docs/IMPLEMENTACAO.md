# Estado da implementação

> **Verificação de 24/11/2026: fluxo principal online conferido no emulador.** O APK ARM64 baixado do GitHub acessa os exemplos do Neon. O responsável realiza cadastro, saída e novo login; a revisão percorre aviso, edição, resposta, resolução, remoção e participação em evento. A falha inicial é recuperada com Tentar novamente. O HTTP 403 observado em consultas automatizadas é um desafio do Cloudflare e não foi reproduzido nesses fluxos nativos. Detalhes, correções e limites estão no registro desta data ao final da página.


O VivaBairro é um aplicativo Flutter para Android com API Fastify/TypeScript e PostgreSQL. A demonstração Android usa [Render](https://vivabairro-api.onrender.com) para a API e Neon para o banco. A edição web da feira tem serviço e banco isolados. Esta página consolida o estado verificado até 02/12/2026, preservando os registros datados das revisões anteriores. Requisitos desejados e funções disponíveis não são a mesma coisa.

## Base verificada em 16/11/2026

- Demonstração online disponível com API no Render e PostgreSQL no Neon. A versão publicada da API é b7c29d2.
- APKs debug ARM64, ARM32 e x86_64 gerados com a URL HTTPS. A variante x86_64 está instalada e foi revisada no emulador Android 16/API 36; as variantes ARM aguardam teste físico. Identificação e hashes ficam em [implantação](IMPLANTACAO.md).
- Resultados dessa revisão: 17 testes da API em 15/11 e 20 testes Flutter em 16/11. Análise Flutter e compilação TypeScript aprovadas em 16/11; lint e formatação da API aprovados na revisão de 15/11. Não se trata de uma nova execução conjunta de todas as verificações. A bateria Flutter de 24/11 é registrada abaixo.
- Designação e revogação de moderador conferidas no Android online, com confirmação do responsável. O servidor limita o papel ao Centro e bloqueia a ação após revogação mesmo na sessão já aberta. A conta temporária foi encerrada.
- Falta o [ensaio final da apresentação](APRESENTACAO.md), além dos testes físicos e das validações para uso real descritas nesta página. E-mail externo, push e IA externa não estão conectados.

## Funcionalidades disponíveis

| Área | Comportamento |
| --- | --- |
| Conta | Cadastro, entrada, saída, perfil, alteração de senha, fluxos de recuperação/verificação e encerramento. Entrega externa de e-mail ainda indisponível. |
| Bairros | Bairro principal, acompanhamentos, feed de um bairro ou dos bairros acompanhados; sem GPS contínuo ou endereço residencial. |
| Feed | Eventos, avisos e comunicados; busca e filtros por tipo, categoria e período. |
| Eventos | Criar e editar conteúdo próprio, confirmar/cancelar presença e controlar capacidade com transação no banco. Sem fila de espera. |
| Avisos e colaboração | Criar, editar, responder, atualizar estado e remover publicações próprias. |
| Moderação | Denúncia, análise humana territorial, motivo, histórico, notificação e pedido de revisão por outro responsável. Denunciar não remove automaticamente. |
| Administração | Gestão de bairros, atribuições e comunicados no município autorizado. Cadastro comum não concede privilégios. |
| Imagens | Uma foto opcional por publicação, validada e armazenada no banco. |
| Notificações | Central interna e lembretes de eventos com preferências; sem push no sistema operacional. |

A [cobertura dos requisitos](../10-requisitos/requisitos-funcionais-nao-funcionais.md) detalha critérios e limites. A [arquitetura](../8-arquitetura-tecnica/visao-arquitetura.md) explica as responsabilidades.

## Conta e dados

Senhas usam hash scrypt com sal. Tokens aleatórios têm hash armazenado no servidor e sessões com prazo de sete dias. O aplicativo utiliza armazenamento seguro para credenciais. Recuperação e verificação usam códigos de uso único com validade de 30 minutos; recuperar a senha revoga sessões.

A caixa de e-mails local atende somente contas fictícias do seed, domínio @vivabairro.test, requisição loopback e DEMO_MODE ativo fora de produção. Não é uma caixa pública e não está habilitada online. Há preparação de fila SMTP com TLS, mas nenhum provedor externo conectado.

Encerrar a conta exige senha e confirmação. O processo remove sessões, preferências, imagens e conteúdo público, substitui identificação e textos pessoais e preserva referências técnicas mínimas. Não equivale a política jurídica de retenção nem apaga backups automaticamente. O último administrador municipal não pode encerrar a conta sem sucessão; ainda não existe interface para transferir essa responsabilidade.

Rascunhos ficam em preferências locais, separados por conta e publicação. Não são criptografados como credenciais. Não há leitura offline do feed nem envio automático de publicações pendentes.

## Imagens e lembretes

Fotos aceitam JPG, PNG ou WebP até 2 MB. O servidor valida conteúdo e resolução, remove metadados e converte para JPEG. Acesso exige sessão e permissão. As imagens ficam no PostgreSQL; limites de volume por conta e armazenamento de objetos precisam de decisão para escala. Uploads não publicados permanecem para retomada do rascunho; falta política de limpeza.

Lembretes internos cobrem eventos confirmados nas próximas 24 horas, respeitam preferência, presença ativa e cancelamento e evitam duplicação. Com JOBS_ENABLED ativo, o processamento ocorre a cada minuto enquanto a API está em execução; npm run jobs:run permite uma rodada manual. A suspensão do serviço gratuito pode atrasar esse processamento. Não há notificação externa com o aplicativo fechado.

## Interface e acessibilidade

O [SVG de referência](../9-prototipo-interface/prototipo-wireframes.md) orienta cores e hierarquia. A navegação usa Início, Publicar e Meu perfil. Material 3 apoia controles e estados; datas e mensagens usam português brasileiro. Formulários preservam texto em erro e oferecem confirmação, carregamento e recuperação. Grupos de ações mantêm intervalos de 12 pixels e espaço ao quebrar linha.

Diálogos rolam com teclado aberto, seletores acomodam texto ampliado e o conteúdo respeita a área segura inferior do Android. Cartões expõem ação e rótulo semântico, títulos são cabeçalhos e estados não dependem só de cor. A [página de testes](../rt03/usabilidade-e-testes.md) registra revisão visual, fonte ampliada e TalkBack, com capturas e limitações.

## Evidências técnicas iniciais — 08/11/2026

A API registra 16 testes aprovados no executor e Flutter registra 18 testes aprovados, além de análise estática sem problemas. Um roteiro nativo de criação, edição, resolução e remoção de aviso passa no emulador Android 16/API 36 com API local. Lint, formatação, compilação e testes constam na [execução de CI](https://github.com/carlosfrochaf/VivaBairro/actions/runs/42490292213) do commit 5fd363e. Esses resultados não são testes em aparelho físico nem certificação de acessibilidade.

A revisão inclui autoria, escopo territorial, proteção da última vaga, revisão por outro responsável, persistência entre instâncias, formatos de imagem, códigos, encerramento de conta e deduplicação de lembretes. O override de minimatch 11.0.5 na ferramenta de lint trata o advisory GHSA-g3hv-75wg-m249; deve permanecer somente enquanto necessário às dependências transitivas.

## Ambiente online e dados fictícios

A API está publicada no Render Free, em Virginia, conectada ao Neon PostgreSQL 18 em São Paulo. Migrações, saúde e operações de cadastro, sessão, gravação/leitura e autorização são verificadas por HTTPS. A conta do responsável possui papel administrativo municipal, com atribuição transacional e auditada. Isso não representa validação institucional de prefeitura.

O banco online contém oito autores fictícios, 12 eventos, dez avisos e 12 imagens, participações e respostas. Não há senhas públicas dessas contas nem outros papéis privilegiados criados pela carga. O script scripts/prepare-online-demo.mjs gera SQL para operação manual, sem conexão remota automática. A importação é idempotente, validada duas vezes em schema isolado; não sobrescreve publicações existentes.

O seed local é um conjunto separado: 14 eventos, 11 avisos e um comunicado, incluindo exemplos iniciais. A senha local vem de SEED_PASSWORD e não deve ser copiada para o ambiente online. npm run demo:refresh reagenda eventos cadastrados pelo seed para apresentações futuras, sem apagar publicações da interface.

![Feed online com exemplos fictícios](screenshots/android-feed-online.png)

![Administração municipal no Android](screenshots/android-admin-online.png)

APKs debug ARM64, ARM32 e x86_64 são gerados para apresentação; x86_64 está conferido no emulador. As variantes ARM não têm teste físico registrado. Configuração e comandos ficam em [hospedagem](IMPLANTACAO.md) e [demonstração](APRESENTACAO.md).

## Pendências para uso real

Faltam teste em aparelho físico, desempenho em release, orientação horizontal, avaliação com moradores e revisão completa com leitor de tela. A revisão TalkBack não avalia áudio, e fotos ainda possuem descrição genérica. E-mail externo, push e IA externa não estão conectados.

A equipe precisa definir validação de autoridade municipal, operação da moderação, retenção e descarte, limpeza de imagens, backup e restauração, observabilidade e resposta a incidentes. O limitador de requisições é local por processo; múltiplas instâncias exigem controle compartilhado. Assinatura de distribuição e teste de carga também não estão concluídos. Não há promessa medida de tamanho, memória ou taxa de quadros.

As [referências](../referencias-e-pesquisa.md) apoiam as escolhas técnicas e o [relatório de IA](../rt03/relatorio-ia.md) explica a autoria assistida. Não há registro de revisão humana integral do código.

## Revisão da moderação — 15/11/2026

As notificações descrevem a ação em português, apresentam o motivo e indicam o caminho para pedir revisão quando aplicável. A leitura de notificações também traduz mensagens antigas no formato técnico, sem alterar o registro de auditoria. O resultado do recurso distingue conteúdo restaurado de decisão mantida. A tela de decisões do autor identifica a ação, e o diálogo de análise identifica o resultado que será registrado.

Verificação local: 17 testes aprovados no executor da API com PostgreSQL real; 19 testes Flutter aprovados; análise Flutter sem problemas; lint, formatação e compilação TypeScript aprovados. O novo teste de widget verifica ação, motivo e acesso ao pedido de revisão em uma lista preenchida. Notificações antigas têm teste de conversão sem alterar mensagens de outros tipos.

A API do commit b7c29d2 está publicada no Render. O roteiro HTTPS contra Render/Neon utiliza quatro contas descartáveis, sendo duas com moderação temporária somente no Centro, autorizada pelo responsável. Foram aprovados:

- Denúncia sem ocultação automática, motivo obrigatório, notificação em português e ausência do identificador do denunciante na fila.
- Manter conteúdo, pedir correção, ocultar evento e remover aviso; o conteúdo oculto/removido fica indisponível para outra conta.
- Recurso do autor, rejeição de pedido duplicado, bloqueio de revisão pela mesma pessoa e análise independente, tanto mantendo a decisão quanto restaurando conteúdo.
- Remoção e restauração de resposta: somente o autor da resposta pode recorrer, mesmo quando outra pessoa é dona da publicação.
- Bloqueio sem login, bloqueio de ação de conta comum, filtro por bairro e impedimento de moderar o próprio conteúdo.
- Revogação dos dois moderadores: ações retornam 403 mesmo usando sessões ainda abertas.

As quatro contas estão encerradas; não há permissões temporárias ativas nem publicações de teste visíveis. Dois registros de denúncia de teste ainda abertos foram encerrados pelo operador após a limpeza, somente para os conteúdos descartáveis. O encerramento usa anonimização lógica e preserva referências técnicas; não é eliminação física de toda auditoria. Conteúdo e permissões das contas existentes não são usados como alvo dos testes.

As designações e revogações temporárias desse roteiro HTTPS são feitas pelo operador no Neon, com registro de auditoria. Essa execução não comprova o funcionamento da tela administrativa online; os resultados do aplicativo são registrados separadamente abaixo.

![Implantação das correções de moderação no Render](screenshots/render-moderacao-publicada.png)

## Revisão Android e administração — 16/11/2026

O ambiente Android está restaurado, com SDK, ferramentas de compilação e emulador Android 16/API 36. O APK atualizado é compilado com a URL HTTPS da API e instalado no emulador. Na abertura após inatividade, a conexão apresenta uma falha recuperável; a ação Tentar novamente permite chegar à tela de entrada quando o serviço volta a responder.

A administração de moderadores informa o bairro na confirmação, permite cancelar sem alteração e diferencia carregamento, erro e lista vazia. Os controles ficam desabilitados durante o envio, e a revogação identifica a conta e o bairro no rótulo acessível. Essas mudanças ajudam a conferir o alcance da ação antes de modificar uma permissão.

A verificação automatizada aprova 20 testes Flutter e a análise estática não aponta problemas. A compilação TypeScript também passa. O novo teste percorre designação, cancelamento e revogação com uma lista preenchida, largura de 360 pixels e texto ampliado em duas vezes e área de teclado de 300 pixels; usa respostas simuladas e não equivale a teste online.

A sessão administrativa está autenticada no emulador. Foram percorridos Meu perfil, Administrar moderadores, lista vazia, preenchimento de e-mail, seleção do Centro e confirmação com o escopo territorial explícito. Nessas telas, com fonte padrão, não foram observados cortes ou sobreposição. A designação online é confirmada após o responsável concluir a ação no emulador: a conta aparece na lista, e a API retorna apenas o papel de moderador do Centro. A conta acessa a fila de moderação, que está vazia nesta verificação. A listagem administrativa não retorna contas para esse moderador, e uma tentativa de alterar designações é recusada com HTTP 403. A revogação também é concluída no emulador: a lista volta ao estado vazio. Usando a mesma sessão da conta de teste, a API passa a retornar nenhum papel, e uma tentativa de moderar um registro descartável é recusada com HTTP 403 por falta de escopo. A conta de teste é encerrada ao final, sua sessão retorna 401 e as credenciais temporárias são removidas do arquivo local. Nenhuma permissão temporária desta rodada permanece ativa. Teste em aparelho físico, desempenho em release e avaliação com moradores continuam pendentes.


![Confirmação de moderação restrita ao Centro](screenshots/android-confirmacao-moderador.png)

![Moderador de teste designado somente no Centro](screenshots/android-moderador-designado.png)

![Lista após revogação do moderador de teste](screenshots/android-moderador-revogado.png)

## Distribuição para apresentação — 24/11/2026

Os APKs online ARM64 e ARM32 estão disponíveis no GitHub Releases, com links em [Demonstração e APK](APRESENTACAO.md). Foram conferidos os hashes e a presença da URL da API online nos dois pacotes. A publicação distribui os mesmos artefatos da revisão Android; não representa novos testes funcionais, novo teste físico ou uma atualização da API. Os registros de implementação e testes acima permanecem com suas datas originais.

## Ensaio do APK publicado — 24/11/2026

O arquivo ARM64 foi baixado diretamente do GitHub Releases. Seu SHA-256 é `1521de1eff2734029826e6efe88b99b7d1e73155efdd06e8fb12bb584472fda6`, igual ao publicado. O emulador API 36 informa suporte a x86_64 e arm64-v8a; o APK ARM64 foi instalado preservando os dados existentes. Isso continua sendo emulação, não teste em celular físico.

Na primeira tentativa, o pacote exibe a mensagem de falha de conexão e a opção Tentar novamente. Consultas automatizadas a /health e /api/config retornam HTML de desafio do Cloudflare, HTTP 403, antes da resposta JSON esperada. Nesse momento a investigação aguarda a autenticação do responsável no Render. Essa observação inicial é preservada aqui; o resultado da continuação está abaixo.

![Falha de conexão na abertura do APK baixado da release](screenshots/android-release-conexao-bloqueada.png)

### Continuação do ensaio e correções

Após a autenticação no Render, o painel mostra a API ativa e os registros de inicialização e migração. A consulta pelo navegador a /health retorna `{"ok":true}`. No mesmo APK, Tentar novamente permite abrir a entrada e carregar os bairros. O responsável cria uma conta comum no Centro, sai e entra novamente, sem fornecer a senha ao assistente. O feed autenticado apresenta eventos e imagens de outros autores.

O roteiro nativo confirma publicação de aviso fictício, localização pela busca, edição do título, mudança para Resolvido, envio de resposta e remoção com histórico. A remoção retira o conteúdo dos demais moradores; o autor ainda consegue consultá-lo como Removido. Essa exceção é confirmada no código da API e a mensagem do aplicativo é ajustada para explicá-la. Não houve uma segunda sessão de morador para repetir esse isolamento nesta rodada; os testes anteriores de moderação registram esse comportamento entre contas.

Foi criado no Centro o evento **Encontro de demonstracao - evento ficticio**, em 15/12/2026, das 18h às 20h no horário do emulador, com uma vaga e local fictício. A presença é confirmada, a inscrição aparece em Minhas atividades e o evento indica Lotado. Ao cancelar a presença, a contagem retorna a zero e as inscrições reabrem. O evento permanece disponível para ensaio; o aviso descartável é removido. Revisar a data antes de outra apresentação, pois eventos passados não aceitam inscrição.

![Feed do APK baixado do GitHub](screenshots/android-release-feed-24nov.png)

![Aviso editado e resolvido](screenshots/android-release-aviso-editado-resolvido-24nov.png)

![Confirmação de presença online](screenshots/android-release-presenca-24nov.png)

![Vaga liberada após cancelamento](screenshots/android-release-vaga-liberada-24nov.png)

O ensaio identifica uma inconsistência no seletor de horário: com o Android configurado para 12 horas, o relógio em português mostra 24 horas, mas rejeita 18:00 digitado. O diálogo passa a usar explicitamente 24 horas. Um teste de regressão reproduz a rejeição antes da correção e passa depois. O término sugerido usa o início mais duas horas. Contagens também distinguem participante/vaga no singular.

A abertura passa a informar que está conectando e que o primeiro acesso pode demorar. A consulta inicial de configuração aguarda até 60 segundos; as demais requisições mantêm 15 segundos. Timeout de escrita orienta conferir se a ação foi concluída antes de repetir. Respostas HTML inesperadas e desafios identificados por `cf-mitigated: challenge` têm mensagens específicas; o aplicativo não tenta contornar a proteção.

O início lento do serviço gratuito é compatível com a falha inicial, mas não há captura da resposta dessa primeira chamada nativa que prove sua causa. O 403 observado inicialmente nas consultas automatizadas limitou esse caminho de verificação; não é correto declarar que o Cloudflare foi corrigido ou que cadastro e login falharam por 403. Nenhuma proteção ou configuração de segurança do Render é desativada e a API permanece no commit b7c29d2.

Verificação local após as correções: **25 testes Flutter aprovados e análise estática sem problemas**. A nova bateria cobre espera de 30 segundos na configuração, timeout de escrita, desafio HTTP, resposta não JSON e digitação de horário. Não representa teste físico, medição de desempenho, revisão integral com TalkBack nem ensaio completo de moderação entre várias contas nesta data. A publicação da versão corrigida e seus hashes ficam em [implantação](IMPLANTACAO.md).

### Verificação da revisão 2

O APK ARM64 corrigido é instalado sobre a versão anterior e preserva a sessão. A abertura mostra a mensagem de conexão e carrega o feed online. O seletor aceita 18:00 redigitado, retorna ao editor e a edição do evento é salva na API.

![Horário aceito no APK corrigido](screenshots/android-release-horario-corrigido-24nov.png)

### Rechecagem HTTP ao final do ensaio

As consultas automatizadas a `/health` e `/api/config` voltam a responder **HTTP 200 com JSON**, sem o cabeçalho de desafio, ao final de 24/11. A configuração informa modo de demonstração desativado, e-mail indisponível e push não configurado. Não houve alteração de proteção, credencial ou configuração da hospedagem para obter esse resultado. O 403 inicial é registrado como ocorrência intermitente cuja causa específica permanece desconhecida, e não como bloqueio ainda reproduzido na última consulta.

### Ensaio público da EXPOUNA em 25/11/2026

No navegador, uma sessão de visitante abriu o feed do Centro, consultou o evento “Manhã de jogos na quadra” e recebeu a confirmação de inscrição. Pela API pública, duas sessões de visitantes permitiram verificar o ciclo de um aviso. O autor criou, editou e removeu a publicação. O segundo visitante viu a edição no feed e, após a remoção, a publicação saiu da busca. O QR code foi decodificado e seu conteúdo conferido com o endereço publicado no Render.

### Modo escuro — 1/12/2026

Adicionada preferência de modo escuro no perfil. A escolha aplica tema escuro Material 3 no aplicativo e fica salva localmente no dispositivo, mantendo-se após fechar e abrir novamente. O seletor altera a aparência sem mudar os dados da conta. Revisão visual realizada no emulador Android 16/API 36, incluindo perfil e navegação inferior. Build debug x86_64 instalado e aberto no emulador; análise estática Flutter sem problemas. Ainda não foi feita revisão visual de todas as telas neste tema. A prévia Web da feira tem uma compilação independente e precisa ser recompilada para refletir alterações do Flutter.

### Publicação de APKs com tema escuro — 02/12/2026

A release `demo-2026-12-02-dark-mode` disponibiliza APKs debug ARM64 e ARM32, além do x86_64 para emulador, acompanhados por `SHA256SUMS.txt`. O código correspondente está no commit `a833efb`. A interface do modo escuro foi inspecionada no emulador API 36; os pacotes ARM não tiveram teste em aparelho físico. O link principal e o QR code da demo web permanecem iguais, pois a URL do Render não mudou.
