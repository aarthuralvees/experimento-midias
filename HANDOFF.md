# HANDOFF

Este arquivo é para uma IA que vai continuar este projeto sem poder falar com o autor (Arthur Alves, GitHub `aarthuralvees`). Leia tudo antes de mexer em qualquer coisa. O que se diz sobre o código foi conferido contra ele em dezembro de 2026. O que não foi conferido, ou que só o autor sabe, está marcado como tal na seção 5.

## 1. O que é o projeto e a pergunta sobre o futuro

Um jogo em grupo de bem-estar digital. Amigos criam um grupo, escolhem os sites que mais tomam o tempo deles (Instagram, TikTok, X...), um período de uma semana ou um mês e, se quiserem, um limite diário. Quem passa menos tempo nesses sites fica no topo do ranking. Há sequências de dias dentro do limite, chat e uma linha do tempo de eventos do grupo. **O jogo só mede e compara. Nunca bloqueia nada.** A inspiração são apps de desafio entre amigos, como o Gym Rats.

Este repositório é a versão para computador: uma extensão de navegador (que mede o tempo) e um site (que mostra o placar). Existe também um app Android do mesmo jogo, que usa o mesmo banco de dados. O código do Android **não está aqui** e você não tem acesso a ele.

**De onde veio.** O projeto nasceu da disciplina CIN0055 (Tendências em Mídia e Interação, CIn/UFPE), tema "bem-estar digital e design de fricção". Primeiro houve um experimento, em outro repositório (https://github.com/aarthuralvees/experimento-midias): um feed de curiosidades usado sem pausas por metade da turma e com uma pausa de 6 segundos a cada 15 posts pela outra metade, seguido de perguntas de memória. Quem teve as pausas lembrou um pouco mais, mas por pouco, e havia poucas pessoas, então não dá para concluir nada. Na conversa depois, a sugestão foi parar de atrapalhar o uso e criar algo que dê uma perspectiva mais humana. Daí o jogo. Você não precisa do repositório do experimento para continuar este.

**A pergunta sobre o futuro** mudou ao longo do trabalho. Antes: "uma pausa no feed faz a pessoa reter mais do que o scroll livre?". Agora: "o que muda o uso quando o limite vem de outras pessoas e não de uma regra imposta pelo feed?". O contexto é um futuro em que pausas e limites podem virar obrigação legal e o tempo de tela deixa de ser a métrica de bem-estar. O jogo existe para ajudar a responder isso. Ainda não há resultado: ver a seção 5.

## 2. O que é cada parte

É um workspace npm com duas aplicações e um backend.

| pasta | para que serve |
|---|---|
| `extension/` | extensão do Chrome, Edge e Brave. **É ela que mede** o tempo nos sites do grupo e tem a interface completa no popup. |
| `website/` | o site, com as mesmas telas em tela grande, uma página inicial e o download da extensão. **Não mede nada**: uma página web não enxerga as outras abas. |
| `shared/src/` | código usado pelos dois: chamadas ao Supabase (`api.ts`), telas (`ui/`), estilos, lista de sites prontos (`presets.ts`), tipos. |
| `supabase/migrations/` | `0001_init.sql` (tabelas, regras de acesso, ranking e sequências, vindo do app Android) e `0002_web.sql` (grupos web). |
| `scripts/` | `zip-extension.mjs` gera o `.zip` da extensão; `make-icons.mjs` gera os ícones. |
| `DEPLOY.md` | como publicar o site e a extensão. |
| `README.md` | visão geral e instruções em inglês. |

Tecnologia: Vite, React 19, TypeScript, react-router, supabase-js (login, banco, tempo real), extensão Manifest V3.

**Como o rastreio funciona** (`extension/src/background.ts`):
- Um service worker observa a aba ativa. O tempo só conta com um site do grupo na janela em foco e a pessoa não ociosa (2 minutos sem teclado ou mouse). Subdomínios contam (`m.instagram.com`), e alguns sites têm apelidos (X também vale `twitter.com`).
- A cada cerca de 5 minutos ele envia os segundos do dia para `daily_usage` e avisa que está vivo (`report_tracking`). Sem aviso por 12 horas, o grupo vê "sem sinal".
- Só o domínio e os segundos saem do navegador. Endereços completos e conteúdo nunca.

**Como o site e a extensão se separam do Android:** cada grupo tem `platform` (`android` ou `web`) e cada cliente só mostra os seus. Os sites ficam como domínios na coluna `group_apps.package_name`.

## 3. Premissas e decisões que não se deve desfazer

| decisão | motivo |
|---|---|
| **Nunca bloquear nem limitar o uso, só medir e comparar.** | É o centro do projeto. O experimento que originou o jogo mostrou pouco efeito da fricção, e bloquear tira a escolha da pessoa. A pergunta atual só faz sentido se a escolha continua com ela. |
| **Os sites ficam como domínios na coluna `group_apps.package_name`** (ex.: `instagram.com`), sem tabela nova. | Reaproveita as tabelas, as regras de acesso (RLS), o ranking e as sequências do app Android sem mudar nada. |
| **Cada grupo tem `platform` (`android` ou `web`) e cada cliente só mostra os seus** (filtro `.eq('platform', 'web')` em `shared/src/api.ts` e `extension/src/background.ts`). | Nomes de pacote do Android e domínios não são comparáveis. Mudar isso é um projeto novo (ver passo 3 dos próximos passos), não uma correção rápida. |
| **Só domínio e segundos são guardados.** Nunca endereços completos, histórico ou conteúdo das páginas. | Privacidade. É dita ao usuário na página inicial, no manifesto e no `DEPLOY.md`. Não aumente o que é coletado. |
| **Ranking e sequências são calculados no banco** (funções `get_leaderboard` e `day_is_clean` em `supabase/migrations/0001_init.sql`; o total de cada pessoa é a soma de `daily_usage.seconds` de todos os pacotes do grupo), não nos clientes. | Garante que o site, a extensão e o Android mostram o mesmo resultado. |
| **Menos tempo é melhor**: o ranking ordena do menor para o maior total. | É a regra do jogo. |
| **Só a chave pública do Supabase** (a "publishable" ou a "anon") nos clientes. **Nunca** `service_role` ou chave "secret". | As variáveis `VITE_*` vão para o código público do site e do `.zip`. |
| **Confirmação de e-mail desligada** no Supabase. | O cadastro do site e da extensão não tem fluxo de confirmação. Ligar quebra o cadastro. |
| **Grupo travado depois de iniciado**: ninguém entra depois do "Start the game", e o dono não sai, só apaga o grupo. | Regra vinda do app Android (`join_group` e `leave_group`). Mudar afeta o Android também. |
| **Um computador por conta.** | Cada envio sobrescreve o total do dia. Dois computadores se atropelariam. |

Premissa de fundo: o jogo funciona entre amigos que confiam uns nos outros. Qualquer pessoa pode desligar a extensão. O que o sistema faz é mostrar "sem sinal" depois de 12 horas, não impedir.

## 4. Como instalar e rodar do zero

Requisitos: Node 20 ou mais novo, npm, um navegador Chromium (Chrome, Edge ou Brave) e um projeto Supabase.

```bash
git clone https://github.com/aarthuralvees/group-well-being-web
cd group-well-being-web
grep -c apple package-lock.json || true   # tem que imprimir 0 (ver armadilha 1); o "|| true" é porque o grep sai com erro quando não acha nada
cp .env.example .env                      # preencher VITE_SUPABASE_URL e VITE_SUPABASE_ANON_KEY
npm ci
npm run typecheck
npm run dev:web                           # site em http://localhost:5173
npm run build:ext                         # gera extension/dist
```

Para carregar a extensão: `chrome://extensions` > modo desenvolvedor > "Load unpacked" > pasta `extension/dist`. Depois de reconstruir, aperte o ícone de recarregar no cartão da extensão. `npm run dev:ext` reconstrói a cada alteração.

`npm run build:ext` gera `extension/dist` e também grava `website/public/wellbeing-extension.zip` (ignorado pelo git) para a página `/install`. `npm run build` faz isso e ainda monta o site em `website/dist`. Um `.env` na raiz serve para os dois apps.

Sem um Supabase real, o site e a extensão abrem mas mostram "Supabase is not configured". **Os valores do `.env.example` (`https://xxxx.supabase.co` e `eyJ...`) são de enfeite e contam como "não configurado"**: o código rejeita qualquer URL que contenha `xxxx` (`shared/src/client.ts`). Troque os dois. O `typecheck` e o `build` funcionam com valores de mentira que não contenham `xxxx` (por exemplo `VITE_SUPABASE_URL=https://example-project.supabase.co` e `VITE_SUPABASE_ANON_KEY=fake-key`), o que basta para verificar que o código compila. O `build` do site avisa que um arquivo passa de 500 kB. É só um aviso.

Se o seu ambiente não deixa rodar o servidor de desenvolvimento em segundo plano, `npm run typecheck` e `npm run build` já provam que o código compila. Ver o site funcionando com dados exige um Supabase real.

Banco: no editor SQL do Supabase, rode `0001_init.sql` (**só se o projeto ainda não tiver as tabelas** `profiles`, `groups`, `group_apps`, `group_members`, `daily_usage`, `messages`, `events`) e depois `0002_web.sql`. Para saber se o 0002 já rodou:

```sql
select
  exists (select 1 from information_schema.columns
          where table_schema = 'public' and table_name = 'groups' and column_name = 'platform') as has_platform_column,
  exists (select 1 from pg_proc p join pg_namespace n on n.oid = p.pronamespace
          where n.nspname = 'public' and p.proname = 'create_web_group') as has_web_function;
```

Os dois valores devem ser `true`. O 0002 pode ser rodado de novo sem problema; o 0001 não.

Para testar com duas pessoas: a pessoa A cria conta, cria um grupo, escolhe sites e aperta "Start the game". A pessoa B cria conta e entra com o código de convite (ou abre `/join/CODIGO` no site). Visitar um site do grupo por um ou dois minutos. O cartão do popup atualiza na hora; o placar, em até 5 minutos ou ao reabrir o popup. Sozinho, dá para testar com dois perfis do navegador, cada um com a extensão.

## 5. Estado atual

**Funciona (conferido por quem escreveu este arquivo, rodando o código em dezembro de 2026):**
- `npm ci`, `npm run typecheck` e `npm run build` passam em uma cópia limpa do repositório.
- O site está no ar em https://group-well-being-web.vercel.app/ (o título e a descrição carregam).
- O banco já tem as tabelas do `0001`, vindas do app Android.

**Funciona segundo o autor, mas você não pode conferir:**
- Criar grupos pelo app Android e pela extensão.

**Não foi conferido:**
- Se o `0002_web.sql` está aplicado no Supabase de produção (use a consulta acima).
- Se links diretos como `/join/CODIGO` funcionam em produção. O arquivo de reescrita está em `website/vercel.json`, e a Vercel só lê o `vercel.json` da pasta raiz do projeto (ver armadilha 4).
- O teste completo: duas contas, grupo, entrar por convite, iniciar, visitar um site rastreado e ver o tempo no placar.
- Se o jogo mudou o comportamento de alguém. Não há nenhum dado sobre isso. É a pergunta do projeto e ainda está em aberto.

**Quebrado ou limitado, por decisão de projeto:**
- Um grupo criado no Android não aparece no site nem na extensão, e o contrário também. Parece um erro para quem usa, mas é a separação por `platform`. O site chega a entrar no grupo Android pelo convite (`join_group` não filtra plataforma), mas depois não o lista.

**Não existe:**
- Testes automatizados. Não há nenhum arquivo de teste no repositório.
- A extensão não está na Chrome Web Store, só como `.zip` com "Load unpacked".
- Toda a interface está em inglês.
- Um grupo que funcione nas duas plataformas.

## 6. Próximos passos, em ordem

1. **Conferir a produção.** Rode a consulta do `0002`. Faça o teste completo da seção 4 com duas contas. Abra um link `/join/CODIGO` direto no navegador.
2. **Se o link direto der 404**, crie um `vercel.json` na raiz do repositório com `{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }` e publique. Se funcionar, ajuste o `DEPLOY.md` (passo 5 da opção A), que hoje afirma que o arquivo de `website/` basta. Os dois textos se contradizem: o `DEPLOY.md` diz que `website/vercel.json` basta e a armadilha 4 diz que, com a raiz do projeto vazia, ele não é lido. A armadilha 4 é a mais provável, mas ninguém confirmou em produção. O servidor local (`npm run dev:web`) responde em `/join/ABC` de qualquer jeito, então ele não serve de prova.
3. **Decidir se grupos devem funcionar nas duas plataformas.** Se sim, o caminho é: uma coluna `kind` em `group_apps` (ou uma lista de equivalentes por app, como Instagram = `com.instagram.android` + `instagram.com`), a criação de grupo pedindo os dois, a remoção do filtro `.eq('platform', 'web')` nos dois lugares citados na seção 3, cada cliente rastreando só o seu tipo, e mudanças no app Android. O ranking já soma segundos de todos os pacotes, então o total de telefone e navegador se somaria. Peça confirmação ao autor antes, porque envolve o app Android.
4. **Traduzir a interface para português**, se o público for a turma.
5. **Testar o jogo de verdade com um grupo pequeno** e observar se a competição entre amigos muda o uso. É isso que a pergunta atual quer responder.
6. **Opcional:** publicar na Chrome Web Store (`DEPLOY.md`, seção 2) e adicionar testes para `shared/src/presets.ts` (`matchApp`, `normalizeDomain`) e para as chamadas do `api.ts`.

## 7. Armadilhas que já aconteceram

1. **O `package-lock.json` chegou a apontar para o registro privado `npm.apple.com`**, porque o npm da máquina do autor estava configurado assim. A Vercel falha em `npm install` com `ENOTFOUND npm.apple.com`. Já foi corrigido (`registry.npmjs.org`). Antes de qualquer commit do lockfile, rode `grep -c apple package-lock.json` (deve dar 0) e `npm config get registry` (deve ser `https://registry.npmjs.org/`).
2. **A Vercel criou uma cópia do repositório** com o nome `group_well_being_web` (com sublinhados) quando o autor tentou publicar pela primeira vez. O projeto da Vercel ficou ligado à cópia e os commits do repositório certo (`group-well-being-web`, com hífens) não chegavam. Se o build não refletir seu commit, confira a linha `Cloning ... Commit:` no começo do log da Vercel e em **Settings > Git** o repositório conectado.
3. **Variáveis `VITE_*` são gravadas na hora do build.** Mudar uma variável na Vercel só vale depois de um novo deploy. `VITE_SITE_URL` (a URL final, sem barra no fim) só é conhecida depois do primeiro deploy, então são necessários dois deploys. Ela é usada nos links de convite, e na extensão não há fallback para o endereço da página: sem ela, o convite copiado pela extensão é só o código.
4. **Raiz do projeto na Vercel.** A configuração correta é: preset **Vite**, Root Directory vazio (a raiz do repositório, necessário porque o build também monta a extensão), Install `npm install`, Build `npm run build`, Output `website/dist`. Com a raiz assim, o `website/vercel.json` não é lido, e o `website/public/_redirects` é só da Netlify.
5. **O painel do Supabase mudou os nomes das chaves.** A "anon key" agora aparece como **Publishable key** (`sb_publishable_...`). Ela funciona na variável `VITE_SUPABASE_ANON_KEY`. As chaves antigas (`eyJ...`) estão em "View legacy API keys" e serão desativadas no começo de 2027. A URL do projeto está em **Connect** ou em **Integrations > Data API**.
6. **O Supabase gratuito pausa depois de uma semana sem uso.** Abra o painel antes de uma demonstração.
7. **O banco é compartilhado com o app Android.** Não rode o `0001_init.sql` de novo (falha com "already exists") e leia o SQL antes de mexer em tabelas, para não quebrar o Android.
8. **A extensão não rastreia** outros navegadores, janelas anônimas (a menos que a pessoa permita nas configurações da extensão) nem aplicativos de computador.
9. **O ambiente em que uma IA roda pode não ter acesso de escrita ao GitHub.** Você pode clonar este repositório para leitura, mas só o autor consegue fazer `git push`. A cópia que você recebeu pode nem ter a pasta `.git`, e então não há histórico de commits para consultar. Entregue as mudanças como arquivos ou como instruções de comando, e diga claramente o que você não conseguiu acessar.
10. **`npm audit` aponta 1 vulnerabilidade de severidade alta em `adm-zip`** (dependência de desenvolvimento, usada só em `scripts/zip-extension.mjs`). Todos os avisos são sobre **extrair** arquivos zip de fontes não confiáveis. O projeto só **cria** o zip, a partir da própria pasta `extension/dist`, então o risco prático é baixo. A correção (`npm audit fix --force`) instala a versão 0.6.1, que é uma mudança incompatível; teste `npm run build:ext` depois de aplicá-la.

## 8. De que contas e chaves o projeto depende

Nenhuma chave está neste arquivo, e nenhuma deve estar em nenhum arquivo do repositório (o `.env` está no `.gitignore`).

| conta | para que | o que se precisa |
|---|---|---|
| **GitHub** `aarthuralvees` | este repositório, público | acesso de escrita para o `git push` |
| **Supabase**, plano gratuito, organização `group-wellbeing`, projeto `midias-interação Project` (o nome tem acento e espaço; para ter certeza de que é o projeto certo, compare a URL dele com a de `VITE_SUPABASE_URL`) | banco, login e tempo real, compartilhado com o app Android | a URL do projeto e a chave pública (publishable ou anon) para o `.env` e a Vercel. A chave `secret` ou `service_role` **não** é necessária. |
| **Vercel** | hospeda o site em https://group-well-being-web.vercel.app/ | as variáveis `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` e `VITE_SITE_URL` configuradas no projeto |
| **Chrome Web Store** | só se a extensão for publicada (taxa única de US$ 5) | opcional, ainda não existe |

## Teste do handoff

Uma IA nova, sem nenhum contexto da conversa em que este arquivo foi escrito, recebeu só uma cópia limpa deste repositório (com `HANDOFF.md` e `AGENTS.md`, sem a pasta `.git`) e a instrução: "Leia o HANDOFF.md, rode o projeto e proponha o próximo passo." Pediu-se um relatório do que fez e de onde o texto a deixou em dúvida.

**Qual IA:** um agente Claude (do mesmo modelo que ajudou a escrever o texto), iniciado sem contexto dentro da mesma sessão. Isso é uma limitação: uma IA de outra família, aberta numa conversa nova pelo próprio autor, pode se perder em pontos diferentes. Vale repetir o teste assim antes da entrega final. Uma versão anterior deste texto, escrita por engano em torno de outro repositório, foi testada duas vezes antes de ser descartada. O que aprendi nessas rodadas (o aviso sobre `grep -c`, onde o ranking soma os pacotes e a contradição entre o `DEPLOY.md` e a armadilha 4) já estava incorporado quando esta versão foi testada.

**Onde se perdeu:**
- Não se perdeu de verdade. Conseguiu instalar (`npm ci`), rodar `typecheck` e `build` com valores de mentira e conferir no código as afirmações das seções 3, 5 e 7.
- Os valores do `.env.example` não passam como configuração real (contêm `xxxx`), e o texto não dizia isso. Funcionou porque usou o valor de mentira do próprio texto.
- O texto não dizia que `build:ext` também grava o `.zip`, nem mencionava o aviso de arquivo grande no `build`, nem o aviso do `npm audit` sobre `adm-zip`.
- A cópia que recebeu não tinha `.git`, então não pôde consultar o histórico de commits citado na armadilha 2.
- Não conseguiu ver o site funcionando: o ambiente bloqueou o servidor de desenvolvimento em segundo plano.

**O que corrigi no texto por causa disso:** expliquei na seção 4 que os valores do `.env.example` são de enfeite e por quê, que `build:ext` grava o `.zip` e que o aviso de tamanho é inofensivo; acrescentei o que fazer se o ambiente não deixa rodar o servidor em segundo plano; acrescentei a armadilha 10 sobre o `adm-zip`; e avisei na armadilha 9 que a cópia recebida pode não ter `.git`. Essas correções não foram testadas de novo.

**O que o teste não cobriu:** o site em produção (o ambiente da IA bloqueou o endereço), o Supabase, o carregamento da extensão no navegador e o rastreio de tempo. A IA só confirmou que o jogo instala, passa no `typecheck` e compila. Esses pontos continuam marcados como "não conferido" na seção 5.
