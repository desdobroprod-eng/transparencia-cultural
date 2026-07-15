# Contribuindo

Obrigado por querer contribuir com o Portal Transparência Cultural. Este é um projeto cívico — cada melhoria ajuda o cidadão a fiscalizar melhor o dinheiro público da cultura.

## Como contribuir

1. Faça um **fork** deste repositório.
2. Crie uma branch descritiva: `git checkout -b minha-melhoria`.
3. Faça suas mudanças e teste localmente (veja o README).
4. Abra um **Pull Request** para a `main`, explicando o quê e o porquê.
5. A mudança passa por revisão antes de ser mesclada.

Ninguém faz push direto na `main` — tudo entra por PR revisado. Seu fork é seu; o original só muda com aprovação.

## Princípios inegociáveis (leia antes de mexer nas regras)

Este projeto lida com **nomes de pessoas e empresas reais**. Por isso:

- **Indício não é acusação.** Nenhuma mensagem pode afirmar irregularidade, fraude ou má-fé. Use sempre linguagem condicional: "ponto a verificar", "a apurar", "divergência que merece conferência".
- **Termos proibidos na interface:** "abusivo", "fraude", "testa de ferro", "laranja", "superfaturamento", "criminoso", "culpado". Se sua regra precisa de um rótulo, ele descreve o **dado** ("capital social menor que o contrato"), não a **intenção**.
- **Sempre com fonte.** Todo número precisa apontar para o registro oficial de origem.
- **Coincidência não prova identidade.** Cruzamentos por nome são pistas para checagem documental, nunca conclusões.
- **Nunca comprometa a precisão do recorte.** Antes de alargar o filtro de cultura, cheque se não entra obra, saúde, educação, combustível. Precisão vale mais que cobertura.

PRs que quebrem esses princípios não serão mesclados, por mais úteis que sejam tecnicamente.

## Dados nunca entram no repositório

- **Não faça commit de dados coletados** (`frontend/public/data/*.json`, caches). Eles contêm nomes e são gerados localmente a partir das fontes públicas.
- O `.gitignore` já bloqueia isso. Se algum dado escapar no seu PR, será pedido para removê-lo.

## Boas primeiras contribuições

- **Novo ente:** adicionar um município/estado precisa só do CNPJ do órgão publicado no PNCP (`ENTES_ALVO` em `collector/run.py`).
- **Regras:** melhorar ou adicionar uma regra de sinalização em `backend/domain/rules/`.
- **Recorte de cultura:** casos de falso positivo/negativo no filtro (`_eh_cultura` em `collector/run.py`).
- **Acessibilidade / i18n / testes** no frontend.

## Estilo

- **Python:** claro e direto; funções pequenas; sem dependência nova sem necessidade.
- **TypeScript/React:** componentes funcionais; Tailwind; sem lógica pesada no componente.
- **Comunicação:** commits e PRs em português.

## Reportando um problema de dado

Se um número parece errado ou um sinalizado parece injusto, abra uma **issue** com o link da fonte oficial. Correções de dado têm prioridade.

## Licença

Ao contribuir, você concorda que sua contribuição será licenciada sob **AGPL-3.0** (código), como o resto do projeto.
