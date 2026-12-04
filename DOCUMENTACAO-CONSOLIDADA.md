# Guia interno --- SAP Business One, Association One e integrações

> **Status:** versão inicial baseada em quatro transcrições de
> treinamento gravadas em junho de 2026.\
> **Público-alvo:** suporte de TI, administração do sistema e
> desenvolvedores.\
> **Objetivo:** registrar os fluxos demonstrados, facilitar o
> atendimento e criar uma base de conhecimento evolutiva para a equipe.

## Sobre esta documentação

Este guia transforma demonstrações gravadas em procedimentos
consultáveis. Ele não substitui as regras internas, a documentação
oficial do fornecedor nem a validação dos responsáveis pelos processos
financeiros.

### Como interpretar o conteúdo

-   **Demonstrado:** procedimento descrito ou executado nas gravações.
-   **A validar:** ponto em que a transcrição está incompleta, confusa
    ou depende de regra interna que não foi explicada.
-   **Cuidado:** operação que pode afetar usuários, permissões,
    cobranças, títulos, pagamentos ou dados de produção.

As transcrições possuem trechos com reconhecimento de voz impreciso.
Nomes de menus e módulos foram mantidos próximos do que foi falado;
confirme a nomenclatura na instalação utilizada pela equipe.

## Índice

1.  [Visão geral da arquitetura](#1-visão-geral-da-arquitetura)
2.  [Acesso ao ambiente e navegação](#2-acesso-ao-ambiente-e-navegação)
3.  [Usuários, permissões e licenças](#3-usuários-permissões-e-licenças)
4.  [Association One e usuários
    administrativos](#4-association-one-e-usuários-administrativos)
5.  [Financial One: eventos e cobranças
    (LCM)](#5-financial-one-eventos-e-cobranças-lcm)
6.  [Cobrança, título, baixa e
    cancelamento](#6-cobrança-título-baixa-e-cancelamento)
7.  [Relatórios e exportação](#7-relatórios-e-exportação)
8.  [Anuidades, adimplência e regras de
    cálculo](#8-anuidades-adimplência-e-regras-de-cálculo)
9.  [Conciliação e baixa de
    pagamentos](#9-conciliação-e-baixa-de-pagamentos)
10. [Bank Plus e aprovação de
    pagamentos](#10-bank-plus-e-aprovação-de-pagamentos)
11. [SQL Server, scripts e dados de
    especialistas](#11-sql-server-scripts-e-dados-de-especialistas)
12. [APIs e Postman](#12-apis-e-postman)
13. [Diagnóstico rápido](#13-diagnóstico-rápido)
14. [Boas práticas e segurança](#14-boas-práticas-e-segurança)
15. [Lacunas para próximas versões](#15-lacunas-para-próximas-versões)
16. [Origem do conteúdo](#16-origem-do-conteúdo)

------------------------------------------------------------------------

## 1. Visão geral da arquitetura

Nas gravações, o SAP Business One é apresentado como o sistema central
para informações contábeis, financeiras e dados de associados. O
ambiente possui módulos padrão e complementos (*add-ons*) utilizados
pela organização.

### Componentes citados

  -----------------------------------------------------------------------
  Componente                          Finalidade descrita nas gravações
  ----------------------------------- -----------------------------------
  SAP Business One                    Sistema central, com módulos
                                      administrativos, financeiros,
                                      compras, vendas e demais funções
                                      padrão

  Association One                     Complemento relacionado à base
                                      associativa e operações de
                                      associados

  Financial One                       Complemento utilizado para eventos
                                      e lançamentos contábeis manuais que
                                      originam cobranças

  Bank Plus                           Fluxos relacionados a banco e
                                      aprovação de pagamentos

  Portal do associado                 Área externa/associativa em que o
                                      associado consulta informações e
                                      realiza operações, conforme
                                      permissões

  CRM / base de médicos               Sistema legado/base de cadastro
                                      consultada para informações de
                                      médicos e especialistas

  SQL Server                          Acesso a consultas e scripts usados
                                      em relatórios e rotinas específicas

  Postman                             Ferramenta mencionada para
                                      consultar e testar APIs
  -----------------------------------------------------------------------

### Ambientes

Foi relatada a existência de três bases acessíveis no primeiro acesso ao
SAP: duas de teste e uma de produção.

**A validar:** nomes oficiais das bases, finalidade de cada ambiente,
responsáveis pela liberação e procedimento de identificação visual de
produção. Antes de executar qualquer operação, confirme a empresa/base
selecionada.

### Acesso remoto

O acesso ao SAP depende de uma etapa anterior de provisionamento da
máquina/ambiente virtual, citada na gravação como acesso via Sky.One.
Esse provisionamento é solicitado a uma equipe externa; criar o usuário
dentro do SAP não concede, por si só, acesso à máquina virtual.

A gravação também menciona acesso via navegador e uma modalidade
desktop/remota utilizada por um grupo menor, especialmente quando há
necessidade de trabalhar com arquivos no ambiente remoto.

**Fluxo geral:**

1.  Solicitar a criação/liberação do acesso à máquina virtual pelo canal
    de atendimento definido pela organização.
2.  Receber as credenciais e instruções de acesso.
3.  Entrar no ambiente remoto.
4.  Abrir o SAP Business One.
5.  Selecionar a base correta (teste ou produção).
6.  Autenticar-se com o usuário interno do SAP.

------------------------------------------------------------------------

## 2. Acesso ao ambiente e navegação

### Navegação por menus

O treinamento recomenda aprender os caminhos dos menus em vez de
depender exclusivamente da busca. A busca interna pode exigir
correspondência exata, inclusive acentuação.

### Pesquisa x inclusão

Na tela de cadastro de usuários, foi demonstrado que o estado visual
amarelo indica modo de pesquisa. Para incluir um registro, deve-se sair
do modo de pesquisa e acionar **Adicionar**.

Esse comportamento foi apresentado como uma convenção útil para
reconhecer quando uma tela está pronta para localizar registros ou para
inserir novos dados.

### Dica operacional

-   Prefira registrar o caminho completo do menu usado.
-   Anote o nome exato do módulo e da tela.
-   Se a pesquisa não retornar resultado, confira acentos, espaços e
    grafia.
-   Antes de incluir, pesquise para evitar duplicidade.

------------------------------------------------------------------------

## 3. Usuários, permissões e licenças

### 3.1 Dois níveis diferentes de usuário

As gravações distinguem:

1.  **Usuário do ambiente remoto:** permite acessar a máquina/ambiente
    onde o SAP está hospedado.
2.  **Usuário interno do SAP:** permite autenticar-se no próprio SAP
    Business One.

Esses cadastros são independentes. A criação de um não substitui o
outro.

### 3.2 Criar usuário interno do SAP

**Caminho demonstrado:**

`Módulos > Administração > Definição geral > Usuários`

Procedimento geral:

1.  Abrir a tela de usuários.
2.  Sair do modo de pesquisa, se necessário.
3.  Selecionar **Adicionar**.
4.  Informar o código/login seguindo o padrão interno de nomenclatura.
5.  Preencher o nome do colaborador e os dados solicitados.
6.  Associar as filiais necessárias.
7.  Definir a senha inicial conforme o procedimento seguro vigente.
8.  Configurar a troca de senha no próximo login, quando aplicável.
9.  Configurar a política de expiração conforme a política corporativa.
10. Salvar o usuário.
11. Reabrir/localizar o usuário para revisar autorizações e licenças.

**Atenção:** a gravação utiliza senhas de exemplo. Elas foram
deliberadamente omitidas deste guia. Nunca reutilize senhas demonstradas
em treinamento nem registre credenciais reais no GitHub.

### 3.3 Filiais

O treinamento menciona filiais do Rio de Janeiro e de São Paulo, além de
uma filial/departamento com CNPJ próprio e outra opção inativa. A
orientação operacional apresentada foi conceder as filiais necessárias
ao trabalho do colaborador, considerando que algumas pessoas precisam
consultar ou executar atividades em mais de uma unidade.

**A validar:** lista atual de filiais ativas, nomenclatura oficial e
matriz de acesso por área. Não copie automaticamente a configuração de
outro usuário.

### 3.4 Autorizações

As autorizações determinam quais módulos e funções aparecem ou podem ser
acessados pelo usuário. A gravação cita categorias como Administração,
Finanças, Vendas e Compras, além de permissões específicas, como
solicitação de compra.

Procedimento recomendado:

1.  Identificar a função e as atividades que o colaborador executará.
2.  Abrir o cadastro do usuário.
3.  Revisar a aba/seção de autorizações.
4.  Conceder somente os módulos e operações necessários.
5.  Salvar e validar com o usuário.

O treinamento diferencia autorização de licença: uma pessoa pode ter uma
permissão configurada e ainda assim não conseguir utilizar a função se
não possuir a licença apropriada.

### 3.5 Licenças SAP

Foram citadas licenças como **SAP Professional User**, **Limited
Financial** e **Limited Logistics**. A gravação informa que a quantidade
disponível é limitada e que pode ser necessário remanejar licenças de
usuários que não precisam mais delas.

Regras operacionais extraídas do treinamento:

-   Confirmar a necessidade funcional antes de atribuir uma licença.
-   Verificar disponibilidade.
-   Se não houver licença disponível, avaliar remanejamento com o
    responsável.
-   Não remover licenças de usuários sem confirmar o impacto.
-   Algumas funções financeiras podem exigir combinações específicas de
    licenças.

**A validar:** matriz atualizada de licenças, quantidade contratada,
usuários responsáveis e combinação exigida para cada função.

### 3.6 Usuários conectados e sessões presas

Quando alguém fecha apenas a aba ou janela, a sessão pode continuar
registrada no SAP.

**Caminho demonstrado para consultar conexões:**

`Módulos > Administração > Utilitários > Mandantes conectados`

Uso:

1.  Consultar os usuários conectados.
2.  Identificar a sessão que precisa ser encerrada.
3.  Confirmar com o usuário antes de desconectar.
4.  Encerrar somente a sessão correta, seguindo a permissão disponível.

A gravação mostra que o próprio usuário em edição pode não aparecer como
uma sessão que o operador consiga derrubar. Também mostra que alterações
recentes no cadastro podem exigir fechar e reabrir a tela antes de
prosseguir.

**Cuidado:** desconectar uma sessão pode interromper uma operação em
andamento. Confirme com a pessoa e com a área responsável.

------------------------------------------------------------------------

## 4. Association One e usuários administrativos

O treinamento descreve um usuário administrativo do Association One
separado do usuário interno do SAP.

### Criar usuário administrativo

**Caminho citado:**

`Association > Área administrativa > Segurança > Usuários`

Procedimento geral:

1.  Abrir a área administrativa.
2.  Acessar Segurança e Usuários.
3.  Incluir um novo usuário.
4.  Informar o nome/login.
5.  Informar o e-mail obrigatório.
6.  Selecionar o perfil indicado pelo responsável do sistema.
7.  Definir senha inicial de acordo com a política vigente.
8.  Marcar o usuário como ativo.
9.  Salvar e testar o acesso.

A gravação utiliza perfil de administrador em um exemplo de treinamento.
Isso não deve ser interpretado como recomendação para conceder perfil
administrativo a todos. Atribua o menor privilégio necessário.

### Desativar usuário ou redefinir senha

O treinamento demonstra duas possibilidades:

-   Desativar o usuário para impedir novos acessos.
-   Manter o usuário ativo e alterar sua senha.

Para desligamentos, a orientação apresentada é remover/desativar o
acesso de pessoas que não fazem mais parte da organização, conforme o
processo interno.

### Licença do Association One

Além do usuário administrativo, foi demonstrada uma configuração de
licença em:

`Association > Operações > Configurações > Licenças de usuário`

A licença controla o acesso à área de cadastro do Association One. A
gravação menciona uma quantidade limitada de licenças e a necessidade de
remanejá-las.

**A validar:** quantidade atual, responsáveis pela concessão e se o
nome/caminho do menu permanece igual na versão instalada.

------------------------------------------------------------------------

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

## 6. Cobrança, título, baixa e cancelamento

### 6.1 Diferença entre cobrança e título

A distinção é importante:

-   **Cobrança/LCM:** lançamento criado no sistema. Conforme a gravação,
    pode ainda não ter sido enviado ao banco.
-   **Título:** registro que segue o fluxo de cobrança bancária. O
    treinamento alerta que, depois de emitido/enviado, o cancelamento
    pode exigir outro procedimento.

Não trate cobrança e título como sinônimos.

### 6.2 Cancelar uma cobrança ainda não enviada ao banco

O treinamento demonstra o cancelamento de uma cobrança que ainda não
havia sido transformada em título bancário.

Fluxo demonstrado:

1.  Localizar o associado.
2.  Abrir a área de títulos em aberto.
3.  Localizar o registro correto.
4.  Usar a ação de cancelamento disponível.
5.  Confirmar a operação.
6.  Atualizar a tela e verificar se o registro deixou de aparecer.

**Cuidado:** não use esse procedimento automaticamente para títulos já
enviados ao banco, pagos ou conciliados. Confirme a situação antes de
agir.

### 6.3 Baixar uma cobrança/pagamento

A gravação demonstra a baixa a partir do cadastro do parceiro de
negócio/associado, consultando o saldo e os títulos relacionados.

Antes de baixar, confirme:

-   Identidade do associado/parceiro de negócio.
-   Código correto.
-   Título correto.
-   Valor efetivamente recebido.
-   Data do pagamento.
-   Data do documento e vencimento.
-   Meio de pagamento.
-   Conta contábil/razão apropriada.
-   Se o registro já foi baixado ou conciliado.

Após a inclusão, retorne ao histórico e confirme que o título aparece
como pago.

### 6.4 Parceiro de negócio x associado

O treinamento explica que um associado também é um parceiro de negócio,
mas nem todo parceiro de negócio é um associado. Um fornecedor, por
exemplo, também pode ser cadastrado como parceiro de negócio.

Por isso, a tela de parceiros de negócio pode apresentar registros que
não são associados. Sempre valide o código e o tipo de cadastro antes de
realizar uma operação financeira.

------------------------------------------------------------------------

## 7. Relatórios e exportação

### 7.1 Gerenciador de consultas

**Caminho demonstrado:**

`Módulos > Gerenciador de consultas`

Relatórios citados:

  -----------------------------------------------------------------------
  Relatório                           Uso descrito
  ----------------------------------- -----------------------------------
  Relatório geral de associados       Consulta ampla de dados
                                      associativos; descrito como muito
                                      extenso

  Status financeiro do sócio          Indica a situação financeira do
                                      associado, como adimplente ou
                                      inadimplente

  Títulos pagos                       Lista cobranças/títulos pagos
  -----------------------------------------------------------------------

Para relatórios menores, a gravação demonstra copiar a tabela pelo menu
de contexto e colar em uma planilha.

### 7.2 Exportar relatórios grandes

Para relatórios extensos, foi demonstrado um fluxo de exportação para
Excel dentro da máquina virtual:

1.  Executar o relatório.
2.  Acionar a exportação para Excel.
3.  Selecionar o formato compatível indicado na tela (a gravação
    menciona Excel 2007).
4.  Aguardar a conclusão da geração.
5.  Localizar o arquivo no ambiente remoto.
6.  Usar a opção de download/transferência do ambiente virtual para
    trazer o arquivo à máquina local.
7.  Abrir e validar o arquivo.

**A validar:** nome atual do botão de exportação, formato homologado e
local padrão de armazenamento.

### 7.3 Personalizar consultas/relatórios

Uma gravação descreve localizar o objeto/campo no banco para identificar
se um associado possui determinada qualificação (TEC) e então
acrescentar a informação a um relatório.

O processo citado envolve:

1.  Identificar qual objeto/tabela contém a informação.
2.  Consultar o campo correspondente.
3.  Entender como o relatório atual é montado.
4.  Adicionar a coluna/campo na consulta.
5.  Definir a posição da nova coluna.
6.  Executar e validar o resultado.

A gravação indica que apenas alguns relatórios utilizados pela equipe
permitem essa personalização no fluxo demonstrado.

**Cuidado:** alterações em consultas devem ser feitas por alguém com
conhecimento de SQL e do modelo de dados. Preserve a consulta original e
valide em ambiente de teste.

------------------------------------------------------------------------

## 8. Anuidades, adimplência e regras de cálculo

### 8.1 Status financeiro

O treinamento apresenta os conceitos operacionais:

-   **Adimplente:** associado sem pendência financeira que afete o
    status.
-   **Inadimplente:** associado com pendência financeira relevante,
    especialmente anuidade vencida, conforme as regras configuradas.
-   **Inativo:** status associativo distinto, que também interfere em
    determinadas rotinas.

A gravação ressalta que nem todo lançamento em aberto necessariamente
causa inadimplência. É necessário identificar a natureza do título e as
regras de negócio aplicadas.

### 8.2 Regra de cálculo

Para a emissão de anuidades em lote, a gravação destaca a importância da
regra de cálculo associada ao cadastro/categoria do associado.

O sistema utiliza a regra de cálculo para determinar o valor que será
aplicado. Se o associado não estiver vinculado à regra esperada, a
emissão pode não ocorrer corretamente.

Checklist antes de emissão em lote:

-   Confirmar o exercício/ano da anuidade.
-   Confirmar os valores aprovados pela área responsável.
-   Validar as categorias de associados.
-   Confirmar o vínculo de cada categoria à regra de cálculo correta.
-   Confirmar os eventos associados a cada categoria.
-   Validar vencimentos e faixas de valor.
-   Executar teste/homologação antes do processamento em massa.

### 8.3 Lançamentos recorrentes e lotes

A gravação menciona `Association > Operações > Lançamentos recorrentes`
e rotinas de geração em lote. Também descreve eventos de anuidade por
categoria e regras que determinam o valor.

**A validar:** procedimento completo de emissão anual, parâmetros de
cada lote, sequência oficial, critérios de elegibilidade e rotina de
reversão. O treinamento não deve ser tratado como autorização para
executar uma emissão em massa sem acompanhamento do Financeiro.

### 8.4 Casos especiais

A gravação cita situações como associados remidos e cobranças de
departamentos/categorias específicas (ex.: CCP). Esses casos possuem
regras particulares e podem gerar status financeiro incorreto se forem
tratados como anuidades comuns.

Encaminhe divergências de regra para a área responsável antes de excluir
ou baixar títulos.

------------------------------------------------------------------------

## 9. Conciliação e baixa de pagamentos

Uma gravação acompanha a análise de pagamentos que aparecem como pagos
em um relatório externo/financeiro, mas ainda não constam baixados no
SAP.

### 9.1 Conferência antes da baixa

A sequência de conferência demonstrada inclui:

1.  Obter o relatório de pagamentos da área financeira/bancária.
2.  Identificar o associado por nome e CPF.
3.  Localizar o cadastro e o código do parceiro de negócio no SAP.
4.  Conferir o título e seu status.
5.  Comparar valor, data de pagamento, data de lançamento e vencimento.
6.  Verificar se há duplicidade.
7.  Verificar o saldo da conta e a reconciliação interna.
8.  Somente então realizar a baixa apropriada.

### 9.2 Datas não são intercambiáveis

O treinamento chama atenção para a diferença entre:

-   Data de lançamento.
-   Data do documento.
-   Data de vencimento.
-   Data de pagamento/transferência.

Use a data correspondente ao campo solicitado. Não substitua a data de
lançamento pela data de pagamento.

### 9.3 Reconciliação interna

A gravação alerta que a consulta de reconciliação interna pode ocultar
títulos dependendo do filtro **Exibir apenas transações não
reconciliadas**. Também orienta ampliar o período de consulta quando
necessário.

**Cuidado:** não faça uma baixa apenas porque o título não apareceu na
primeira pesquisa. Ajuste os filtros, confira o período e valide se o
título já foi reconciliado. A baixa errada pode gerar inconsistência
financeira.

### 9.4 Conferência após a baixa

Depois de registrar o pagamento:

-   Atualize a tela.
-   Verifique se o título aparece como pago.
-   Confira o saldo do parceiro de negócio.
-   Compare o resultado com o relatório de origem.
-   Registre a evidência/solicitação conforme o processo interno.

------------------------------------------------------------------------

## 10. Bank Plus e aprovação de pagamentos

O Bank Plus é descrito como o componente que gerencia fluxos bancários e
aprovação/reprovação de pagamentos.

A gravação cita dois assuntos:

1.  **Aprovação por alçada/centro de custo:** regras que determinam quem
    pode solicitar e quem pode aprovar conforme faixas de valor.
2.  **Administração de pagamentos:** tela em que um aprovador autorizado
    analisa pagamentos de um período e aprova ou reprova.

Também é mencionado que alterações de responsáveis podem exigir
atualização das etapas de aprovação.

**A validar:** matriz vigente de aprovadores, centros de custo, faixas
de valor, substitutos, limites e procedimento de alteração. A gravação
registra valores e nomes que podem estar desatualizados; eles não foram
reproduzidos aqui.

**Cuidado:** não altere alçadas, limites ou aprovadores sem solicitação
formal e aprovação da área financeira/diretoria.

------------------------------------------------------------------------

## 11. SQL Server, scripts e dados de especialistas

### 11.1 Uso de SQL

As gravações mencionam consultas e scripts SQL para:

-   Investigar informações de associados.
-   Identificar objetos/campos usados em relatórios.
-   Criar ou atualizar usuários de um sistema financeiro legado.
-   Incluir registros relacionados a médicos/especialistas aprovados no
    TEC.
-   Consultar dados utilizados por integrações.

O treinamento cita uma pasta compartilhada de fontes/scripts e consultas
mantidas pela equipe. Também alerta que renomear ou alterar arquivos
existentes já causou quebra de dependências.

### 11.2 Regras mínimas para scripts

Antes de executar qualquer script:

1.  Identifique o banco e o ambiente.
2.  Leia o script inteiro.
3.  Entenda se é `SELECT`, `INSERT`, `UPDATE` ou `DELETE`.
4.  Verifique os parâmetros e filtros.
5.  Faça backup ou siga o procedimento de mudança aprovado.
6.  Teste em homologação.
7.  Execute em produção somente com autorização.
8.  Confira a quantidade de registros afetados e valide o resultado.

**Cuidado:** nunca execute scripts de alteração em massa com base apenas
em uma demonstração gravada. Não publique scripts com credenciais, dados
pessoais ou informações internas.

### 11.3 Cadastro de médicos e especialistas (TEC)

Uma das gravações demonstra a inclusão de pessoas aprovadas no TEC por
meio de tabelas relacionadas ao cadastro de médicos e especialistas.

Dados citados como necessários no fluxo demonstrado:

-   Nome.
-   CPF.
-   Estado.

O processo descrito é, em linhas gerais:

1.  Receber a planilha/lista oficial.
2.  Padronizar os dados na ordem esperada.
3.  Verificar se o médico já existe.
4.  Inserir o registro na tabela de médicos, se necessário.
5.  Recuperar o código gerado.
6.  Inserir o vínculo/registro correspondente na tabela de
    especialistas.
7.  Informar a data pertinente, conforme orientação da área responsável.
8.  Validar se o registro aparece no sistema/site consumidor.

A gravação também menciona uma consulta/script em lote para inserir
vários registros, mas o SQL completo e o esquema das tabelas não fazem
parte desta documentação.

**Cuidado:** CPF é dado pessoal. Use somente em ambiente autorizado,
restrinja acesso às planilhas e não inclua dados reais de associados em
repositórios GitHub.

### 11.4 Sistema financeiro legado e usuários

A gravação descreve a criação e manutenção de usuários de um sistema
financeiro legado por meio de etapas SQL em mais de uma base/tabela. O
processo exige verificar se o usuário já existe e, quando for novo,
realizar todas as etapas de cadastro e permissão.

Também foi demonstrada redefinição de senha por script, pois a aplicação
não oferece uma opção de redefinição na interface apresentada.

**A validar:** nome oficial do sistema, bancos envolvidos, tabelas,
scripts aprovados, campos obrigatórios, permissões e procedimento seguro
de redefinição. Por envolver credenciais e alterações diretas no banco,
esta rotina deve ser mantida em documentação restrita, separada deste
README público/interno geral.

------------------------------------------------------------------------

## 12. APIs e Postman

O treinamento cita APIs utilizadas por sistemas externos para consultar
dados do associado e o estado de cobranças relacionadas ao TEC.

### 12.1 API de pagamento do TEC

Finalidade descrita:

-   Consultar uma pessoa/CPF.
-   Verificar informações de cobrança relacionadas ao TEC.
-   Identificar se o pagamento está em aberto ou pago.
-   Consultar a data de pagamento e o item relacionado.

A gravação explica que o sistema externo consome essa API. Se o
pagamento esperado não aparecer no retorno, pode haver uma falha em
alguma etapa da integração ou do fluxo de pagamento.

### 12.2 API de dados do associado

Finalidade descrita:

-   Retornar informações do associado.
-   Consultar status financeiro.
-   Consultar situação ativo/inativo.
-   Consultar categoria e idade.
-   Informar se possui TEC, conforme os dados disponíveis.

Foi citado o uso dessa API por outro sistema para consultar o status
financeiro do associado.

### 12.3 Diagnóstico de integração

Ao investigar uma divergência:

1.  Identificar qual sistema originou a consulta.
2.  Identificar qual endpoint/API é utilizado.
3.  Reproduzir a consulta com dados de teste/autorizados no Postman.
4.  Conferir parâmetros enviados.
5.  Conferir código de resposta e conteúdo retornado.
6.  Comparar com o cadastro e os títulos no SAP.
7.  Registrar horário, identificador de correlação e evidências sem
    expor dados pessoais.
8.  Encaminhar ao responsável pelo sistema consumidor ou pela API.

**A validar:** URLs, métodos HTTP, autenticação, ambientes, exemplos de
payload, códigos de resposta, limites e responsáveis. Esses detalhes não
estão suficientemente documentados nas transcrições e não devem ser
presumidos.

------------------------------------------------------------------------

## 13. Diagnóstico rápido

  -----------------------------------------------------------------------
  Sintoma                             Verificações iniciais
  ----------------------------------- -----------------------------------
  Usuário não consegue abrir o SAP    Confirmar acesso à máquina virtual,
                                      credencial do ambiente remoto,
                                      usuário SAP e base selecionada

  Usuário acessa SAP, mas não vê um   Conferir autorizações e licença
  módulo                              atribuída

  Usuário não consegue executar       Conferir licença financeira,
  função financeira                   autorização e permissão específica
                                      do evento

  Usuário parece continuar conectado  Consultar Mandantes conectados e
  após fechar a janela                confirmar se a sessão permanece
                                      ativa

  Usuário não consegue acessar        Conferir usuário administrativo,
  cadastro no Association One         status ativo e licença do
                                      Association One

  Cobrança não aparece no cadastro    Conferir associado/parceiro de
                                      negócio, código, evento e status do
                                      lançamento

  Cobrança aparece com descrição      Conferir a descrição/observação
  inesperada                          configurada no cadastro do evento

  Título não aparece na consulta      Conferir filtros, período e opção
                                      de transações não reconciliadas

  Pagamento consta no relatório, mas  Conferir duplicidade, título,
  não no SAP                          datas, valor, reconciliação e baixa

  Associado permanece inadimplente    Identificar títulos vencidos que
                                      afetam o status e conferir se são
                                      anuidades ou casos especiais

  Associado não entra em lote de      Conferir categoria, regra de
  anuidade                            cálculo e vínculo do evento

  Pagamento do TEC não é reconhecido  Consultar o retorno da API e
  pelo sistema externo                comparar com o status do
                                      título/pagamento no SAP

  Consulta/relatório não retorna o    Identificar objeto, campo e origem
  campo esperado                      dos dados antes de alterar a
                                      consulta
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 14. Boas práticas e segurança

-   **Privilégio mínimo:** conceda somente os acessos necessários à
    função.
-   **Separação de ambientes:** teste em homologação antes de produção.
-   **Dupla conferência financeira:** valide associado, título, valor,
    datas e conta antes de baixar ou cancelar.
-   **Não compartilhar credenciais:** cada pessoa deve utilizar seu
    próprio usuário, conforme política interna.
-   **Não registrar senhas:** este repositório não deve conter senhas,
    tokens, strings de conexão ou chaves.
-   **Proteger dados pessoais:** não versionar CPF, e-mail, telefone,
    dados financeiros ou planilhas reais.
-   **Preservar scripts:** não renomear ou editar scripts compartilhados
    sem avaliar dependências.
-   **Rastreabilidade:** registre solicitação, responsável, data,
    ambiente e resultado de mudanças relevantes.
-   **Mudanças controladas:** alterações em contas contábeis, alçadas,
    licenças, regras de cálculo e integrações precisam de validação do
    responsável de negócio.
-   **Revisão por pares:** scripts de escrita e operações financeiras
    devem ser revisados por outra pessoa autorizada.

### Checklist antes de uma operação em produção

-   [ ] Solicitação formal identificada.
-   [ ] Associado/parceiro de negócio confirmado.
-   [ ] Ambiente/base de produção confirmados.
-   [ ] Dados e valores conferidos.
-   [ ] Permissões e aprovações necessárias confirmadas.
-   [ ] Risco e possibilidade de reversão avaliados.
-   [ ] Evidência do resultado registrada.

------------------------------------------------------------------------

## 15. Lacunas para próximas versões

Os vídeos cobrem muitos fluxos, mas alguns pontos precisam de
documentação adicional antes de serem tratados como procedimentos
definitivos.

  -----------------------------------------------------------------------
  Tema                                Informação que falta/precisa ser
                                      validada
  ----------------------------------- -----------------------------------
  Acesso remoto                       Portal oficial, formulário/chamado,
                                      responsáveis, SLA e procedimento de
                                      primeiro acesso

  Ambientes SAP                       Nomes das três bases e critérios de
                                      uso

  Licenças                            Matriz completa de licenças,
                                      limites e combinações por função

  Filiais                             Lista atual de filiais ativas e
                                      matriz de acesso

  Association One                     Perfis oficiais, licença, fluxo de
                                      ativação e desativação

  Eventos/LCM                         Dicionário de campos e validação
                                      contábil de cada tipo de evento

  Cobranças x títulos                 Fluxo completo desde LCM até banco,
                                      cancelamento e baixa

  Anuidades                           Processo oficial de emissão em
                                      lote, categorias, regras de cálculo
                                      e exceções

  Conciliação                         Procedimento completo com telas,
                                      filtros e critérios para casos
                                      divergentes

  Bank Plus                           Matriz atual de alçadas,
                                      aprovadores e limites

  SQL Server                          Diagrama do banco, dicionário de
                                      dados e scripts aprovados

  Usuário financeiro legado           Fluxo seguro e validado de criação,
                                      alteração e desativação

  TEC                                 Modelo das tabelas, script
                                      aprovado, validações e tratamento
                                      de duplicidade

  APIs                                Documentação OpenAPI/Swagger,
                                      autenticação, endpoints e exemplos
                                      sem dados reais

  Relatórios                          Inventário de consultas,
                                      proprietário e definição de cada
                                      campo
  -----------------------------------------------------------------------

### Próximos capítulos sugeridos

1.  Cadastro de itens e produtos.
2.  Períodos contábeis e cadastro de bancos.
3.  Emissão de anuidades em lote, ponta a ponta.
4.  Criação de chamados para o fornecedor do SAP.
5.  Integrações via Postman, com exemplos sanitizados.
6.  Procedimentos SQL aprovados e dicionário de dados.
7.  Fluxos de aprovação do Bank Plus com matriz atualizada.

------------------------------------------------------------------------

## 16. Origem do conteúdo

Esta primeira versão foi consolidada a partir dos quatro arquivos de
transcrição enviados:

  -----------------------------------------------------------------------------------------
  Arquivo                                               Conteúdo aproveitado
  ----------------------------------------------------- -----------------------------------
  `GMT20260615-143640_Recording_1600x900-pt-BR.docx`    Usuários SAP, permissões, licenças,
                                                        Association One, eventos, LCM,
                                                        cobranças e relatórios

  `GMT20260616-114945_Recording_1600x900-pt-BR.docx`    Visão geral do ambiente, navegação,
                                                        usuários, licenças, módulos, regras
                                                        associativas, SQL, sistemas legados
                                                        e APIs

  `GMT20260615-174431_Recording_1600x900-pt-BR.docx`    Inclusão de médicos/especialistas
                                                        aprovados no TEC e consulta à base
                                                        de médicos

  `GMT20260616-182158_Recording_1920x1080-pt-BR.docx`   Conferência de pagamentos,
                                                        conciliação, baixa de títulos e
                                                        datas financeiras
  -----------------------------------------------------------------------------------------

### Histórico de versões

  -----------------------------------------------------------------------
  Versão                  Data                    Alterações
  ----------------------- ----------------------- -----------------------
  0.1                     2026-12-03              Estrutura inicial
                                                  consolidada a partir
                                                  das quatro transcrições

  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Contribuindo com este guia

Ao adicionar um procedimento:

1.  Use um título claro e inclua o objetivo.
2.  Informe o caminho do menu.
3.  Liste pré-requisitos e permissões necessárias.
4.  Descreva os passos em ordem.
5.  Inclua validações posteriores e riscos.
6.  Marque dúvidas como **A validar**.
7.  Não inclua dados reais, credenciais ou informações pessoais.
8.  Registre a origem do procedimento e a data da revisão.


---

## Anexo — Anuidade 2027: evento, regras de cálculo e lançamento recorrente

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


---

## Anexo — Pagamento com cartão e parcelamento no Association One

# Pagamento com cartão e parcelamento no Association One

> **Origem:** transcrição `GMT20261013-143213_Recording_1920x1080-pt-BR.docx`  
> **Status:** investigação de configuração; a gravação não valida uma configuração definitiva em produção.

## Objetivo

Documentar a investigação sobre a opção de parcelamento de cobranças pagas com cartão no portal/Association One, incluindo condições de pagamento, configuração da adquirente e a restrição relacionada a títulos recorrentes.

## 1. Sintoma relatado

Na gravação, os participantes investigam por que uma cobrança aparece com apenas uma parcela, apesar de haver expectativa de permitir parcelamento no cartão.

Também é discutido o status de inadimplência e a impossibilidade de gerar ou testar determinado título após o vencimento. A conversa não estabelece uma regra definitiva sobre a tolerância de pagamento até o fim do dia; esse comportamento precisa ser validado com o responsável pelo sistema.

## 2. Verificar condições de pagamento no SAP

Caminho sugerido durante a conversa:

`SAP > Administração > Definição > Parceiros de negócios > Condições de pagamento`

Os participantes verificam se existem condições de pagamento cadastradas e observam um caso em que o número de prestações aparece como zero.

A gravação não demonstra que a criação de uma condição de pagamento no SAP, por si só, habilite parcelamento no cartão no portal.

## 3. Verificar configuração de cartão no painel administrativo

A investigação segue para o painel administrativo do Association One, nas configurações gerais de cartão/pagamento.

Na gravação:
- A adquirente utilizada é identificada verbalmente como Cielo.
- É localizada uma opção chamada **“Permitir número de parcela”**.
- Também é encontrada a opção **“Permitir parcelar somente em títulos de recorrência”**.

Os participantes fazem um teste alterando temporariamente a opção relacionada a títulos de recorrência e observam mudança na apresentação das parcelas. Em seguida, orientam restaurar a configuração original.

**Importante:** não alterar essas opções em produção apenas com base no teste gravado. A mudança pode afetar a política de pagamento e o comportamento do portal.

## 4. Restrição de parcelamento em títulos recorrentes

A mensagem exibida durante a investigação informa que, quando a opção **“Permitir parcelar somente em títulos de recorrência”** está marcada, o parcelamento fica disponível somente para títulos de recorrência.

A conversa levanta a hipótese de que, se a anuidade for criada no SAP como evento/título comum, e não como recorrência, o portal apresentará apenas uma parcela.

Essa hipótese é coerente com a mensagem observada, mas a gravação não conclui uma validação completa do fluxo em ambiente controlado.

## 5. Adquirente e integração

A conversa identifica Cielo como a adquirente utilizada para cartão. Outros nomes de adquirentes são mencionados apenas durante a confirmação verbal e não devem ser tratados como configurações ativas.

**Pendente de validação:** confirmar com a equipe responsável:
- Configuração efetivamente ativa da adquirente.
- Quantidade máxima de parcelas permitida.
- Regras de juros e parcelamento sem juros.
- Se o parcelamento depende do tipo de título/evento ou de configuração adicional no portal.
- Se há diferença entre pagamentos iniciados pelo portal e pagamentos processados por outra jornada/sistema.

## Checklist de diagnóstico

- [ ] Identificar o título e confirmar se é recorrente ou comum.
- [ ] Conferir o status e o vencimento do título.
- [ ] Verificar as condições de pagamento cadastradas no SAP.
- [ ] Conferir a configuração de cartão no painel administrativo.
- [ ] Confirmar a adquirente e os parâmetros com a equipe responsável.
- [ ] Verificar a opção “Permitir número de parcela”.
- [ ] Verificar a opção “Permitir parcelar somente em títulos de recorrência”.
- [ ] Testar em homologação com título e cartão de teste autorizados.
- [ ] Restaurar as configurações originais após o teste, caso tenham sido alteradas.
- [ ] Registrar o resultado e obter aprovação antes de qualquer mudança em produção.

## Cuidados

- Não solicitar, registrar ou compartilhar número completo de cartão, CVV ou credenciais.
- Não alterar configurações de pagamento em produção sem aprovação.
- Não presumir que a possibilidade de parcelar no cartão equivale a parcelamento configurado no SAP.
- Não deixar opções alteradas após testes sem documentar e aprovar a mudança.
- Validar as regras comerciais/financeiras antes de habilitar parcelamento.

## Fonte e limitações

Conteúdo extraído da transcrição de 13/10/2026. A gravação contém testes exploratórios e uma alteração temporária seguida de orientação para restaurar a opção. Portanto, este capítulo serve como roteiro de diagnóstico, não como autorização para alterar a configuração.
