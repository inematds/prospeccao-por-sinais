# 📡 Prospecção por Sinais

[![Prospecção por Sinais](guia/assets/banner.jpg)](https://inematds.github.io/prospeccao-por-sinais/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Este é um kit gratuito para quem vende para empresas e quer prospectar sem disparar e-mail para lista fria. A ideia é procurar **sinais**, ou seja, acontecimentos públicos que mostram que uma empresa pode precisar de você agora (uma vaga aberta, um produto lançado, um diretor novo), e só então achar a pessoa que decide e escrever uma mensagem que cita esse sinal. O Claude Code faz o trabalho pesado usando o Clay (uma plataforma de dados de empresas e contatos) e entrega uma planilha para você revisar. Você precisa do Claude Code, de uma conta no Clay (tem plano grátis e teste) e de uma tarde para preencher o contexto do seu negócio.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/prospeccao-por-sinais/guia/**

## Antes de começar

- **Claude Code** ≥ 2.1.91 (precisa de assinatura paga do Claude): `curl -fsSL https://claude.ai/install.sh | bash` (Mac/Linux), `irm https://claude.ai/install.ps1 | iex` (Windows) ou `npm install -g @anthropic-ai/claude-code` — docs: https://docs.claude.com/en/docs/claude-code/overview
- **Conta no Clay** (grátis ou teste de 14 dias).
- **git** (ou baixe o [.zip](https://github.com/inematds/prospeccao-por-sinais/archive/refs/heads/main.zip)) e, só para a skill opcional de sinais, **Node.js** (`npx`).

## Quanto custa

O guia e o kit são gratuitos. Você precisa de uma assinatura paga do Claude e de uma conta no Clay, que cobra por créditos: o plano grátis dá 100 por mês (conferido em 1º de novembro de 2026). Para enviar os e-mails, pode haver gasto com domínio e ferramenta de envio.

- **🧠 IA:** O Claude Code lê seu contexto, comanda o Clay, escreve as mensagens e monta a planilha. Isso gasta o limite do seu plano do Claude.
- **⚙️ Programa, sem IA:** O kit é só de arquivos de texto. Baixar, preencher o contexto, ajustar os sinais e revisar a planilha à mão não gasta IA.
- **🔌 Serviço externo:** O Clay busca empresas, sinais, pessoas e e-mails e gasta créditos da sua conta. O teste de 14 dias dá 1.000 créditos.

## O que vem no kit

Este kit serve para encontrar empresas que deram um sinal público de que podem precisar de você e chegar a quem decide com uma mensagem que cita esse sinal. Para isso, você recebe:

**As peças principais**

- **[Regras do agente](kit/CLAUDE.md)**: diz ao Claude Code para pedir seu ok antes de gastar crédito, testar 10 linhas primeiro e nunca enviar nada.
- **[Prompts dos 7 passos](kit/prompts/passo-a-passo.md)**: traz um pedido pronto por etapa, da lista de empresas à planilha final, para você controlar cada uma.
- **[Prompt único com linha de chegada](kit/prompts/goal-prospeccao.md)**: pede a lista inteira de uma vez e diz ao agente o que precisa estar certo na planilha antes de parar.
- **[Lista de sinais](kit/sinais.yaml)**: reúne 7 sinais de exemplo, em português, cada um com prazo de validade, peso e como achar; você ajusta à sua oferta.
- **[Fichas do seu negócio](kit/contexto)**: guardam em 6 modelos em português o perfil, a oferta, os casos, as provas, as dúvidas comuns e o tom de voz da empresa.

**O que vem junto**

- **[Exemplo preenchido](kit/contexto/exemplo)**: mostra as 6 fichas prontas, em português, de uma empresa inventada, com um e-mail de exemplo, para você ver como preencher.
- **[Modelo da planilha de saída](kit/colunas-csv.md)**: explica as 19 colunas da lista final, com exemplos, e quais linhas devem sair ou ser refeitas.
- **[Checklist da LGPD](kit/checklist-lgpd.md)**: lista cuidados com a lei de dados pessoais antes, durante e depois do envio; não substitui um advogado.
- **[Lista de quem pediu para sair](kit/supressao.csv)**: guarda e-mail, data e motivo de quem não quer mais contato; vem vazia, e o agente é orientado a respeitar.

## O processo, do início ao fim

Quem faz: 🧠 você no Claude Code · ⚙️ Clay/script · 🤖 agente (Claude Code trabalhando sozinho)

| # | Passo | Comando | Quem |
|---|-------|---------|------|
| 1 | Baixar o kit e abrir o Claude Code na pasta | `git clone https://github.com/inematds/prospeccao-por-sinais.git` · `cp -r prospeccao-por-sinais/kit ~/minha-prospeccao` · `cd ~/minha-prospeccao` · `claude` | 🧠 |
| 2 | Instalar o plugin do Clay (Claude Code ≥ 2.1.91) | `/plugin marketplace add clay-run/agent-plugins` · `/plugin install clay@clay-plugins` · "Rode a skill clay:setup" | 🧠 |
| 3 | Preencher o contexto do negócio | editar `contexto/*.md` (modelo em `contexto/exemplo/`) | 🧠 |
| 4 | Definir os sinais | editar `sinais.yaml` · opcional: `npx skills add clay-run/clay-skill-creator --skill customer-signal-generator` | 🧠 + 🤖 |
| 5 | ICP: lista de empresas (10 linhas primeiro) | Passo 1 de `prompts/passo-a-passo.md` | 🤖 + ⚙️ |
| 6 | Sinal de contratação monitorado | Passo 2 | 🤖 + ⚙️ |
| 7 | Agente de pesquisa (lançamento de produto) | Passo 3 | 🤖 + ⚙️ |
| 8 | Decisor só onde há sinal (condição de execução: soma dos pesos dos sinais ativos ≥ 30) | Passo 4 | 🤖 + ⚙️ |
| 9 | E-mail em cascata + verificação | Passo 5 | ⚙️ |
| 10 | Mensagem com contexto (assunto + corpo citando o sinal) | Passo 6 — ou tudo de uma vez com `/goal` (`prompts/goal-prospeccao.md`) | 🤖 |
| 11 | CSV final para revisão | `saida/leads-AAAA-MM-DD.csv` (colunas em `colunas-csv.md`) | 🤖 |
| 12 | Revisão humana | ler as linhas com `revisar = sim`, corrigir | 🧠 |
| 13 | Importar no sequenciador e enviar devagar | importar CSV → campanha; domínio secundário aquecido, poucos envios/dia, spam < 0,3% | 🧠 + ⚙️ |
| 14 | Supressão | quem pediu para sair vai para `supressao.csv` no mesmo dia | 🧠 |

Regra de ouro (está no `kit/CLAUDE.md`): o agente **nunca gasta crédito sem pedir**, **roda 10 linhas antes** e **nunca envia nada**.

## O kit

```
kit/
├── CLAUDE.md                 regras do agente (crédito, 10 linhas, revisão, opt-out, LGPD)
├── contexto/                 6 modelos: perfil-do-negocio, oferta, casos, provas, faq, tom-de-voz
│   └── exemplo/              os mesmos 6, preenchidos com uma empresa FICTÍCIA
├── prompts/
│   ├── goal-prospeccao.md    prompt para /goal com linha de chegada verificável
│   └── passo-a-passo.md      um prompt por passo do fluxo
├── sinais.yaml               sinais de exemplo com janela de validade e peso
├── colunas-csv.md            colunas da planilha de saída
├── checklist-lgpd.md         checklist prático (não é parecer jurídico)
└── supressao.csv             quem pediu para sair
```

## Custos (documentação pública do Clay, conferido em 01/11/2026)

- Grátis: 100 créditos/mês. Teste de 14 dias: 1.000 créditos. Plano Launch: a partir de US$ 185/mês (2.500 créditos + 15.000 ações).
- Na cascata, os fornecedores padrão de e-mail e celular devolvem o crédito quando não acham; celular não está disponível no grátis nem no teste.
- Fonte: https://github.com/clay-run/public-docs

## Referências

- Plugin do Clay para agentes: https://github.com/clay-run/agent-plugins
- Gmail — diretrizes para remetentes: https://support.google.com/a/answer/81126?hl=pt-BR
- LGPD (Lei 13.709/2018): https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm · ANPD: https://www.gov.br/anpd

---

Conteúdo aberto e gratuito do [INEMA.CLUB](https://inema.club).
