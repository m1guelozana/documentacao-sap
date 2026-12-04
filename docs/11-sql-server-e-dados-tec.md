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
