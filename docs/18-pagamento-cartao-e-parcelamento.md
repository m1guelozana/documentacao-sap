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
