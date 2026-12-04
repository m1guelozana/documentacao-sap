## 5. Financial One: eventos e cobranças (LCM)

### 5.1 Conceito de evento

No treinamento, eventos funcionam como cadastros-base para cobranças. Um
evento pode representar um produto ou uma taxa, como a prova TEC ou uma
anuidade.

O evento define informações que serão utilizadas quando o lançamento for
criado, reduzindo preenchimento manual e padronizando relatórios.

### 5.2 Consultar ou criar evento

**Caminho demonstrado:**

`Módulos > Financial One > Eventos > Cadastro de tipo de evento`

Ao configurar um evento, foram destacados os seguintes campos e
cuidados:

-   **Descrição/observação:** pode ser usada para padronizar a descrição
    dos lançamentos.
-   **Produto:** selecionar o produto relacionado.
-   **Conta contábil:** indicar a conta correta para contabilização.
-   **Tipo de evento:** selecionar a classificação apropriada, como
    anuidade.
-   **Filiais:** verificar se as filiais necessárias estão habilitadas.
-   **Usuários autorizados:** definir quem pode emitir LCM a partir
    daquele evento.
-   **Receita recorrente:** a gravação menciona que essa opção não deve
    ser habilitada indiscriminadamente.
-   **Débito/crédito e conta contábil:** não alterar sem orientação da
    área contábil.

Se a conta contábil necessária não existir, o treinamento orienta
solicitar sua criação ao responsável pelo plano de contas/área
financeira, em vez de improvisar uma conta.

### 5.3 Permissões por evento

O cadastro do evento pode restringir quais usuários conseguem emitir
lançamentos. A gravação relata que um usuário de suporte pode receber
erro ao tentar emitir um LCM se não estiver autorizado naquele evento.

Antes de alterar essa lista:

1.  Identificar quem realmente precisa emitir o lançamento.
2.  Confirmar com a área financeira.
3.  Incluir somente os usuários autorizados.
4.  Salvar e testar em ambiente apropriado.

### 5.4 Criar LCM (lançamento contábil manual)

**Caminho demonstrado:**

`Módulos > Financial One > Eventos > Evento`

Procedimento geral apresentado:

1.  Iniciar a inclusão de um evento/lançamento.
2.  Selecionar o evento previamente cadastrado.
3.  Informar o código do associado/parceiro de negócio.
4.  Pressionar `Tab` para carregar os dados relacionados, conforme
    demonstrado.
5.  Informar a data do documento.
6.  Informar a data de vencimento.
7.  Informar o valor.
8.  Conferir a descrição preenchida automaticamente a partir do evento.
9.  Revisar os dados.
10. Adicionar/salvar.

O treinamento enfatiza que o código do associado é utilizado para
localizar o cadastro; informar apenas o CPF não necessariamente preenche
a matrícula/código automaticamente.

**Cuidado:** os valores mínimos e dados fictícios usados na gravação
eram apenas testes. Não crie cobranças reais para testar. Utilize
ambiente de homologação e dados autorizados.

------------------------------------------------------------------------
