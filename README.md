# Documentação interna — SAP Business One e sistemas integrados

> **Status:** versão inicial organizada a partir de quatro transcrições de treinamento gravadas em junho de 2026.  
> **Público-alvo:** suporte de TI, administração de sistemas e desenvolvedores.  
> **Idioma:** português (Brasil).

Este repositório reúne procedimentos demonstrados nas gravações sobre SAP Business One, Association One, Financial One, Bank Plus, rotinas financeiras, SQL Server e integrações.

## Objetivos

- Centralizar o conhecimento operacional e técnico apresentado nos treinamentos.
- Facilitar consultas durante atendimentos e atividades de suporte.
- Registrar caminhos de menus, conceitos e cuidados operacionais.
- Manter uma base evolutiva para revisão pela equipe.

## Como usar

1. Comece por **Arquitetura e acesso** para entender os sistemas e ambientes.
2. Consulte o capítulo relacionado ao processo que estiver executando.
3. Use **Diagnóstico rápido** quando estiver investigando uma falha.
4. Confira **Pendências e validações** antes de tratar um procedimento como regra oficial.

## Índice

| Área | Documentação |
|---|---|
| Fundamentos | [Arquitetura e acesso](docs/01-arquitetura-e-acesso.md) · [Acesso e navegação](docs/02-acesso-e-navegacao.md) |
| Administração | [Usuários, permissões e licenças](docs/03-usuarios-permissoes-e-licencas.md) · [Association One](docs/04-association-one.md) |
| Financeiro | [Financial One](docs/05-financial-one-eventos-e-cobrancas.md) · [Cobranças, títulos e baixas](docs/06-cobrancas-titulos-e-baixas.md) · [Anuidades e adimplência](docs/08-anuidades-e-adimplencia.md) · [Conciliação financeira](docs/09-conciliacao-financeira.md) · [Bank Plus](docs/10-bank-plus.md) |
| Dados e desenvolvimento | [Relatórios e consultas](docs/07-relatorios-e-consultas.md) · [SQL Server e dados TEC](docs/11-sql-server-e-dados-tec.md) · [APIs e Postman](docs/12-apis-e-postman.md) |
| Apoio | [Diagnóstico rápido](docs/13-diagnostico-rapido.md) · [Segurança e boas práticas](docs/14-seguranca-e-boas-praticas.md) · [Pendências e validações](docs/15-pendencias-e-validacoes.md) · [Anuidade 2027: evento e lançamento](docs/17-anuidade-2027-evento-regras-e-lancamento.md) · [Cartão e parcelamento](docs/18-pagamento-cartao-e-parcelamento.md) |
| Governança | [Fontes e histórico](docs/16-fontes-e-historico.md) |

## Estrutura do repositório

```text
sap-documentation/
├── README.md
├── CONTRIBUTING.md
├── .gitignore
├── docs/
│   ├── 01-arquitetura-e-acesso.md
│   ├── 02-acesso-e-navegacao.md
│   ├── 03-usuarios-permissoes-e-licencas.md
│   ├── 04-association-one.md
│   ├── 05-financial-one-eventos-e-cobrancas.md
│   ├── 06-cobrancas-titulos-e-baixas.md
│   ├── 07-relatorios-e-consultas.md
│   ├── 08-anuidades-e-adimplencia.md
│   ├── 09-conciliacao-financeira.md
│   ├── 10-bank-plus.md
│   ├── 11-sql-server-e-dados-tec.md
│   ├── 12-apis-e-postman.md
│   ├── 13-diagnostico-rapido.md
│   ├── 14-seguranca-e-boas-praticas.md
│   ├── 15-pendencias-e-validacoes.md
│   ├── 16-fontes-e-historico.md
│   ├── 17-anuidade-2027-evento-regras-e-lancamento.md
│   └── 18-pagamento-cartao-e-parcelamento.md
├── sql/
│   └── README.md
└── assets/
    └── imagens/
```

## Convenções editoriais

- **Demonstrado:** procedimento descrito ou executado nas transcrições.
- **A validar:** ponto incompleto, ambíguo ou dependente de confirmação interna.
- **Cuidado:** operação com potencial de impacto em acessos, dados ou movimentações financeiras.
- Caminhos de menu e nomes de telas foram preservados próximos ao que foi falado nas gravações.
- Não foram incluídas senhas, tokens ou credenciais mencionadas durante os treinamentos.
- Antes de executar operações, confirme a base/ambiente e as autorizações necessárias.

## Escopo e limitações

Esta documentação registra o conteúdo das transcrições fornecidas. Ela não substitui procedimentos oficiais, políticas internas, documentação do fornecedor nem validação dos responsáveis pelos processos. Trechos com reconhecimento de voz impreciso foram tratados com cautela; informações não sustentadas pelas gravações foram marcadas como pendentes de validação.

## Contribuição

Consulte [CONTRIBUTING.md](CONTRIBUTING.md) para propor correções, novos procedimentos, imagens e exemplos técnicos.

## Licença e distribuição

Repositório destinado ao uso interno. Antes de torná-lo público no GitHub, revise nomes de sistemas, dados operacionais, endereços, exemplos, prints e qualquer informação que possa ser confidencial.
