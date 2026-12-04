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
