<p align="center">
  <img src="docs/capa.png" alt="Portal Transparência Cultural do Brasil" width="100%">
</p>

<h1 align="center">Portal Transparência Cultural do Brasil</h1>

<p align="center">
  <b>A cultura é pública. A fiscalização também.</b><br>
  Fiscalização cidadã dos gastos públicos com cultura — dado oficial, fonte linkada, código aberto.
</p>

<p align="center">
  <a href="https://desdobroprod-eng.github.io/transparencia10/"><img src="https://img.shields.io/badge/portal-ao%20vivo-C8102E?style=flat-square" alt="Portal ao vivo"></a>
  <img src="https://img.shields.io/badge/licença-AGPL--3.0-E2B100?style=flat-square" alt="AGPL-3.0">
  <img src="https://img.shields.io/badge/dados-CC--BY--NC--4.0-1B3A8B?style=flat-square" alt="CC-BY-NC-4.0">
  <img src="https://img.shields.io/badge/Next.js-15-000?style=flat-square&logo=nextdotjs" alt="Next.js">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PRs-bem--vindos-brightgreen?style=flat-square" alt="PRs welcome">
</p>

---

## O que é

Um portal que **reúne dados oficiais** de gastos públicos com cultura e organiza tudo num painel aberto e navegável. Ele coleta contratos, empenhos, emendas parlamentares e cadastros de empresas em fontes 100% públicas, cruza as informações e **sinaliza pontos que merecem verificação** — sempre com linguagem condicional e a fonte de cada dado registrada.

Começou pelo **Maranhão** (Estado + 5 municípios da Grande São Luís) e foi feito para **escalar para qualquer ente do Brasil**: basta um CNPJ de órgão publicado no PNCP.

> **Indício não é acusação.** Os pontos sinalizados são gerados por regras objetivas sobre dados públicos. Não constituem acusação nem prova de irregularidade — toda conclusão depende de verificação documental pelos órgãos de controle (TCE, CGU, MP).

🔗 **Portal ao vivo:** https://desdobroprod-eng.github.io/transparencia10/

## Por que existe

O dinheiro público da cultura sustenta a festa, o ofício e a memória do povo. Ele já é público — mas espalhado em dezenas de portais, formatos e PDFs que ninguém abre. Este projeto **junta, padroniza e publica** de um jeito que qualquer cidadão consegue acompanhar, conferir e cobrar.

## Como funciona

```
   Fontes oficiais            Coletor (Python)              Portal (Next.js)
 ┌────────────────────┐    ┌────────────────────┐       ┌────────────────────┐
 │ PNCP  · SICONFI    │    │  coleta assíncrona │       │  Visão geral       │
 │ Portal MA          │──▶ │  enriquece CNPJ    │  ──▶  │  Contratos         │
 │ Receita (BrasilAPI)│    │  cruza sócio×serv. │  JSON │  Empresas          │
 │ CEIS/CNEP (CGU)    │    │  aplica regras     │       │  Cruzamentos       │
 └────────────────────┘    └────────────────────┘       │  Emendas           │
                                                         └────────────────────┘
```

1. **Coleta** — um pipeline em Python busca contratos no PNCP (por CNPJ do órgão), execução orçamentária no SICONFI, emendas parlamentares e cadastro de CNPJ na Receita (via BrasilAPI).
2. **Enriquece e cruza** — para cada fornecedor busca sócios (QSA), capital social, idade da empresa e sanções (CEIS/CNEP); cruza sócios com servidores públicos.
3. **Sinaliza** — aplica regras objetivas (abaixo) e gera arquivos JSON estáticos.
4. **Publica** — o frontend Next.js (export estático) consome os JSON e é servido no GitHub Pages. Sem servidor, sem banco em produção.

## Fontes de dados (todas públicas)

| Fonte | Uso |
|---|---|
| **PNCP** — Portal Nacional de Contratações Públicas | Contratos (filtro confiável = CNPJ do órgão) |
| **SICONFI** — Tesouro Nacional | Execução orçamentária da função Cultura |
| **Portal da Transparência (MA)** | Empenhos, servidores estaduais, emendas |
| **Receita Federal** via **BrasilAPI** | Razão social, QSA (sócios), capital, situação |
| **CEIS/CNEP** (CGU) | Empresas com sanção vigente |
| **Querido Diário** | Diário Oficial (servidores municipais) |

## Metodologia (resumo)

O que torna o painel confiável — e defensável:

- **Recorte de cultura por palavra inteira.** A classificação usa fronteira de palavra (regex `\b`) para não confundir `cultura` com `puericultura`/`agricultura`, nem nome de rua ("Rio São João") com festa junina. Contrato de pavimentação **não** entra no painel de cultura.
- **Cruzamento sócio × servidor conservador.** Nepotismo só é sinalizado com sobrenomes idênticos **na mesma ordem** ou nome completo igual — e o portal deixa explícito que coincidência de nome **não prova** identidade.
- **Linguagem neutra por princípio.** Nada de "abusivo", "fraude", "testa de ferro". Usa-se "ponto a verificar", "a apurar", "divergência cadastral".
- **Fonte em tudo.** Cada número leva ao registro oficial de origem.

As regras de sinalização vivem em [`backend/domain/rules/`](backend/domain/rules/) e incluem: empresa aberta pouco antes do contrato, capital social muito menor que o valor contratado, valor incompatível com o porte (MEI acima do teto), contrato retificado, empresa sancionada e coincidência de nomes sócio×servidor.

## Privacidade e acesso

O portal separa **agregados públicos** de **detalhe com nomes**:

- A **página inicial é pública** e mostra apenas números agregados (sem nomes).
- O **painel de dados** (que exibe nomes de pessoas e empresas) fica **atrás de senha**, e os dados são **criptografados no build** (AES-256-GCM, chave derivada da senha via PBKDF2). Como o site é estático, isso garante que os arquivos não sejam simplesmente baixados pela URL. Ver [`frontend/scripts/proteger-dados.mjs`](frontend/scripts/proteger-dados.mjs).

## Rodando localmente

Pré-requisitos: **Python 3.12+** e **Node 20+**.

```bash
# 1. Coletor — gera os dados a partir das fontes públicas
cd collector
pip install -r requirements.txt
python run.py                 # gera frontend/public/data/*.json
                              # opcional: --ente sao_luis  |  --ano 2024

# 2. Frontend — painel
cd ../frontend
npm install
npm run dev                   # http://localhost:3000
```

Chaves de API são opcionais (o CEIS/CNEP usa `PORTAL_TRANSPARENCIA_API_KEY` se presente; sem ela, o passo é ignorado sem quebrar). Nenhum dado sensível vem no repositório — você gera o seu a partir das fontes oficiais.

## Estrutura

```
collector/        Pipeline de coleta (Python, httpx assíncrono)
  run.py            Orquestra as fases; aplica o recorte de cultura e as regras
  enrich.py         BrasilAPI (sócios/CNPJ) + servidores estaduais
  emendas_ma.py     Emendas parlamentares de cultura
  notas_ma.py       Execução orçamentária do Estado
backend/          Regras de domínio e coletores auxiliares
  domain/rules/     Motor de sinalização (nepotismo, capital, sanção, …)
frontend/         Portal Next.js (App Router, export estático)
  src/app/          Páginas: inicio, contratos, empresas, cruzamentos, emendas
  src/hooks/        Camada de dados
  scripts/          Criptografia dos dados no build
```

## Contribuindo

Contribuições são muito bem-vindas — código, novas regras, novos entes, correções de metodologia. Veja [CONTRIBUTING.md](CONTRIBUTING.md).

Fluxo: faça um **fork**, crie uma branch, abra um **Pull Request**. Toda mudança passa por revisão antes de entrar na `main`.

**Ideias de contribuição:**
- Adicionar um novo ente (município/estado) — só precisa do CNPJ do órgão no PNCP.
- Refinar o recorte de cultura ou as regras de sinalização.
- Melhorar acessibilidade, i18n, testes.
- Portar o coletor para outras funções orçamentárias (saúde, educação).

## Licença

- **Código:** [AGPL-3.0](LICENSE-AGPL) — quem usar em rede precisa manter aberto.
- **Dados gerados:** [CC-BY-NC-4.0](LICENSE-CC-BY-NC) — uso não comercial com atribuição.

Ver [LICENSING.md](LICENSING.md) para detalhes.

## Créditos

Feito por **[10Dobro Prod](https://10dobroprod.com.br)** — iniciado no Maranhão.
Idealização e direção: Ben-Hur Real Figueiró.

Imagens culturais do portal sob licenças Creative Commons (Wikimedia Commons); créditos por peça no próprio portal.

---

<p align="center"><i>Cada real mal aplicado é uma saia que deixa de rodar, um tambor que deixa de soar.</i></p>
