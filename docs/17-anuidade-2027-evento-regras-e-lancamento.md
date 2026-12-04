# Anuidade 2027: evento, regras de cálculo e lançamento recorrente

> **Origem:** transcrição `GMT20261007-181917_Recording_1440x900-pt-BR.docx`  
> **Status:** procedimento demonstrado parcialmente; há decisões e etapas que precisam de validação com as áreas responsáveis e com o fornecedor do SAP.

## Objetivo

Registrar o fluxo apresentado para preparar a cobrança de anuidade de 2027 no Association One/SAP, incluindo criação ou revisão do evento, configuração das regras de cálculo por categoria e lançamento recorrente em lote.

## 1. Revisar o evento

A gravação parte de um evento já criado para a unidade/ciclo de 2027. Antes de utilizá-lo, foram destacados pontos que precisam de confirmação:

- Nome definitivo do evento.
- Conta contábil e conta de receita que deverão ser utilizadas.
- Confirmação com o responsável pelo plano de contas.
- Usuários autorizados a gerar esse tipo de cobrança.

A demonstração menciona a inclusão de usuários específicos com permissão para gerar a cobrança. A lista final de autorizados deve ser definida pela equipe responsável, não copiada automaticamente da gravação.

## 2. Verificar a relação entre evento, item e conciliação

Foi levantada uma dúvida sobre o item criado para a anuidade e sua relação com o evento no SAP. A preocupação é como o sistema externo/portal (mencionado na gravação como Rubels) identificará a anuidade para conciliação e evitará a criação de cobranças duplicadas.

**Pendente de validação:** confirmar com o fornecedor/equipe responsável se o item precisa estar associado ao evento ou se existe outro mecanismo de identificação e conciliação. A gravação não apresenta uma resposta conclusiva.

## 3. Configurar as regras de cálculo

Caminho mencionado na gravação:

`Association One > Configuração > Cadastros > Cadastro de regra de cálculo`

A orientação demonstrada é configurar uma regra para cada categoria de associado que participa da cobrança.

Categorias citadas incluem:
- Acadêmico de medicina.
- Efetivo.
- Residente.
- Colaborador (a confirmar se entra no processo).

A gravação indica que as categorias podem possuir valores diferentes. Os valores oficiais devem ser fornecidos e confirmados pela área responsável antes do cadastro. Não reutilizar automaticamente valores de ciclos anteriores.

### Campos e parâmetros mencionados

- Evento correspondente ao ciclo de 2027 (na demonstração, foi citado o código 47 em uma base; em outro teste apareceu o código 45).
- Ano/ciclo de referência.
- Valor da anuidade conforme categoria.
- Conta contábil/receita correspondente.
- Tipo de cobrança descrito como LCM na gravação.
- Data de vencimento, com referência ao dia 30 na configuração demonstrada.

> **Atenção:** os códigos 45 e 47 aparecem em contextos/base diferentes na transcrição. Não os trate como códigos universais. Confirme o código correto no ambiente em que o cadastro será realizado.

## 4. Lançamento recorrente em lote

Caminho mencionado:

`Association One > Operações > Lançamento do recorrente`

A demonstração sugere selecionar uma categoria por vez, pois selecionar todos os associados simultaneamente poderia gerar problemas devido ao volume.

O fluxo narrado inclui:
1. Abrir o lançamento recorrente.
2. Conferir o evento e o ano/ciclo selecionado.
3. Conferir se os registros estão associados à regra de cálculo correta.
4. Processar uma categoria por vez.
5. Revisar os dados antes de confirmar a geração dos títulos.

A gravação mostra tentativas de teste e mensagens de falha, mas não comprova um procedimento completo e bem-sucedido de ponta a ponta.

## 5. Datas de lançamento e vencimento

A gravação discute a diferença entre data de lançamento e data de vencimento. Foi levantada a hipótese de que a data de lançamento corresponde ao dia em que a operação é executada e que o vencimento deve ser ajustado conforme o calendário de cobrança.

Também foi mencionado um exemplo com vencimento no dia 30 e uma possível regra de prazo de 30 dias.

**Pendente de validação:** a regra exata de cálculo do vencimento, a data que deve ser informada na tela e o tratamento de vencimentos que caem em finais de semana/feriados não ficaram comprovados na gravação. Validar com o fornecedor e com a área financeira antes de executar em produção.

## Checklist antes de executar

- [ ] Evento e nome aprovados.
- [ ] Conta contábil e conta de receita confirmadas.
- [ ] Usuários autorizados revisados.
- [ ] Item e vínculo necessários para integração/conciliação confirmados.
- [ ] Tabela oficial de valores por categoria recebida.
- [ ] Regras de cálculo revisadas para todas as categorias aplicáveis.
- [ ] Código do evento conferido no ambiente correto.
- [ ] Tipo de cobrança e vencimento validados.
- [ ] Processo testado em homologação com amostra controlada.
- [ ] Resultado conferido antes de qualquer execução em produção.

## Cuidados

- Não executar lote em produção com valores, contas ou datas presumidos.
- Não selecionar todos os associados de uma vez sem confirmação de capacidade e procedimento.
- Não assumir que códigos de evento observados em uma base são válidos em outra.
- Confirmar como o portal identifica títulos já gerados para evitar duplicidade.
- Registrar evidências do teste e aprovação dos responsáveis.

## Fonte e limitações

Conteúdo extraído da transcrição de 07/10/2026. A própria conversa identifica partes do fluxo como suposições dos participantes e solicita confirmação do fornecedor. Este documento preserva essas incertezas e não converte hipóteses em instruções oficiais.
