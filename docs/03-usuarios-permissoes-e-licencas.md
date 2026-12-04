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
