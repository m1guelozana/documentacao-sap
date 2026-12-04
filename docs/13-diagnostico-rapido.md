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
