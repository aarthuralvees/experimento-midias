# Scroll e retenção — relatório do experimento

**CIN0055 — Tendências em Mídia e Interação · Movimento 3 · `alpa2`**
**Repositório:** `aarthuralvees/experimento-midias`
**Link do experimento:** https://aarthuralvees.github.io/experimento-midias/

---

## 1. O que é o experimento, o tema, a tendência e a pergunta

**O que é.** Um feed de posts curtos de curiosidades. Cada pessoa recebe um número, abre a página no celular, sem instalar nada e sem login, e rola o feed por até 5 minutos, do jeito que usaria o seu. Depois responde quatro perguntas rápidas sobre o que viu. A sessão dura cerca de 12 minutos: até 5 de uso, 3 de perguntas e o resto de conversa. Funciona com qualquer número de pessoas.

O número define a versão que a pessoa usa, sem que ela saiba (ímpar = A, par = B):

| Versão | O que acontece |
|---|---|
| **A, scroll livre** | o feed corre sem nenhum aviso |
| **B, com pausas** | a cada 15 posts, uma tela de pausa de 6 segundos antes de continuar |

As perguntas, nesta ordem:

1. Quantos posts você acha que viu?
2. Do que você lembra? (texto livre, até 4 posts)
3. Você ficou mais, igual ou menos tempo do que gostaria?
4. Marque os posts que você viu. A lista mistura 8 posts que a pessoa viu de fato (espalhados ao longo da sessão) com 8 que não chegaram a aparecer. Cada opção é só o assunto ("Um post sobre polvos"), sem imagem, para que lembrar dependa de ter prestado atenção.

A tela final mostra posts vistos, estimativa, reconhecidos e falsos marcados, e revela qual versão a pessoa teve.

**Tema.** Bem-estar digital e design de fricção.

**Tendência de futuro.** Pausas e limites de uso tendem a virar obrigação legal (o README cita ECA Digital, DSA e o acordo da Meta). Se isso acontecer, a métrica de bem-estar deixa de ser o tempo de tela, e o que passa a importar é o que a pessoa realmente retém do que consome.

**Pergunta sobre o futuro.** Uma pausa embutida no feed faz a pessoa reter mais do que o scroll livre, ou ela só espera o contador acabar? A pergunta toca as disrupções 1 e 3 do mapa de tendências do autor.

**Tecnologia emergente.** IA generativa, usada na construção e não ao vivo: 202 posts curtos foram gerados uma vez e estão dentro da página.

---

## 2. Cronologia

O repositório tem 3 commits na branch `main`.

- experimento inicial
- REGISTRO.md
- HANDOF e imagens

---

## 3. Arquitetura

O repositório contém:

| Item | Para que serve |
|---|---|
| `index.html` | O experimento. Página única, com os posts dentro dela. É o que o GitHub Pages serve. |
| `cards.txt` | Os 202 posts (emoji, assunto, título, texto, categoria). |
| `template.html` | A página sem os posts. |
| `build.py` | Junta `template.html` e `cards.txt` em `index.html`. |
| `apps_script.gs` | Recebe as respostas numa planilha do Google (opcional). |
| `README.md` | Apresentação, pergunta, instruções de uso, limites, privacidade e publicação. |
| `REGISTRO.md` | Registro pós-teste, com três partes e uma linha final: o que a turma fez que você não esperava; o que você mudou por causa disso; o que decidiu não mudar e por quê; e uma linha dizendo se a pergunta sobre o futuro ficou mais clara, mais confusa ou mudou. |
| `HANDOFF.md` | Instruções para qual ia pegar o projeto |
| `divulgacao/` | Divulgação do repositório e projeto |

**Parâmetros de teste na URL:** `?c=A` ou `?c=B` força a versão, `?t=30` encurta o feed para 30 s, `?p=5` pausa a cada 5 posts, `?ps=2` pausa de 2 s.

**Fluxo de dados.** O navegador carrega `index.html`, a pessoa usa o feed e responde às perguntas, e o resultado fica no navegador. Só se a constante `ENDPOINT` estiver configurada as respostas são enviadas à planilha do Google.

---

## 4. Tecnologias, modelos e serviços

| Escolha | Por quê | Alternativa descartada e motivo |
|---|---|---|
| Página única em HTML | Abre no celular, sem instalar e sem login |  |
| GitHub Pages | Link público gratuito, com deploy por branch (`main` / root) |  |
| IA generativa para os 202 posts | Quantidade e variedade que o autor não escreveria à mão a tempo, para ninguém acabar o feed em 5 minutos | Escrever à mão: não daria tempo. |
| Posts gerados uma vez e fixos | Todos veem o mesmo universo, o que permite saber o que cada um viu e montar as iscas | Feed real: o autor não saberia o que cada pessoa viu, e sem isso não dá para medir retenção. Feed finito e fixo pequeno: acabaria cedo ou seria igual para todos. Geração em tempo real: fora do escopo. |
| `build.py` | Separa conteúdo (`cards.txt`) de página (`template.html`) |  |
| Google Apps Script e planilha | Coleta opcional das respostas |  |
| "Visto" = pelo menos 0,7 s inteiro na tela | Define de forma operacional o que conta como post visto | Contar qualquer post que passou: o README descarta, pois passar rápido demais não conta e o post nem entra no reconhecimento. |
| Tempo das pausas fora dos 5 min de uso | As duas versões têm o mesmo tempo de feed |  |

---

## 5. Como foi feito, etapa por etapa

O experimento foi idealizado e construído com o auxílio do claude code

---

## 6. Problemas, erros e becos sem saída

Limite de pessoas para participar do experimento

---

## 7. Como foi testado

**Protocolo com a turma** (descrito no README):

1. Mandar o link, sem explicar as versões nem avisar que haverá perguntas de memória.
2. Cada pessoa digita o número que o condutor deu.
3. Dizer só: "use como usaria o seu feed. Pode parar quando quiser."
4. O condutor observa e não conduz: quem para cedo, quem dispensa a pausa sem ler, quem olha o celular do colega, e anota.
5. Ao final, revelar as duas versões e abrir a conversa: quem teve pausa leu a tela ou só esperou? Quem lembrou mais ou menos do que esperava? Quantos posts a pessoa achou que viu e quantos a página contou?

**Escala:** cerca de 14 pessoas.

**O que se esperava:** a versão com pausas reter um pouco mais, com efeito pequeno; várias pessoas só esperarem o contador; a maioria errar a estimativa de posts vistos e marcar alguns que não viu. Possibilidade não esperada: quem teve pausa lembrar menos.


---

## 8. Resultados e aprendizados

Critério declarado no README para a leitura dos resultados: se as pausas não mudarem nada, o mapa do autor perde força na ideia de que a fricção exigida por lei melhora o uso.

---

## 9. Limitações, riscos e o que não funciona

**Limitações declaradas no README:**

- Não mede a geração de conteúdo em tempo real.
- Não é estatística: com cerca de 14 pessoas, serve para observar padrões e surpresas, não para concluir.
- Os posts são só texto e emoji, sem vídeo nem imagem. Um feed real prende por outros meios.
- "Visto" exige pelo menos 0,7 s inteiro na tela. Passar rápido demais não conta, e o post nem entra na pergunta de reconhecimento.
- Na versão B o tempo das pausas não conta nos 5 minutos. As duas versões têm o mesmo tempo de feed, mas B dura mais no relógio.
- As iscas da pergunta 4 são posts da própria reserva que a pessoa não alcançou. Se ela viu quase tudo, entram assuntos de uma lista reserva.

**Privacidade.** A página não pede nome, e-mail nem dado pessoal. Registra o número digitado, a versão, contagens, tempos e as respostas das quatro perguntas, incluindo o texto livre, que pode ser lido por quem conduz. Nada é enviado a menos que o `ENDPOINT` seja configurado. Sem ele, o resultado fica só no navegador da pessoa.

---

## 10. Custos

**Tempo:**  (a sessão com participantes dura cerca de 12 minutos)

---

## 11. O que ficou por fazer

Itens que o README declara como não testados:

- Geração de conteúdo em tempo real.
- Efeito de vídeo e imagem.


## 11. O que corrigi neste relatório

A seção 6 estava vazia, o impedimento maior foi a limitação da quantidade de alunos para o experimento

