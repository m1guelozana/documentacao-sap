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
