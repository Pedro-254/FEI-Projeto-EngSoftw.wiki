<html><body>
<!--StartFragment-->

Atores | Profissional/Reparatur/Cliente
-- | --
Sumário | Liberação do pagamento pela Reparatur para o profissional.
Pré-Condições | O cliente deve confirmar que o serviço foi executado como o planejado e que não houveram divergências no trabalho.
Pós-Condições | O profissional recebe o valor combinado no orçamento.
Ponto de Inclusão | Não há ponto de inclusão.
Ponto de Extensão | Não há ponto de extensão.


<h3>Fluxo Principal:</h3>
<ol>
<li>O profissional executa o serviço</li>
<li>O profissional finaliza o serviço</li>
<li>O profissional confirma à Reparatur que finalizou o trabalho</li>
<li>O cliente recebe o pedido de confirmação da Reparatur, para entender se o serviço foi realizado conforme o esperado</li>
<li>O cliente confirma que o serviço foi finalizado sem problemas</li>
<li>A Reparatur recebe a confirmação dupla</li>
<li>A empresa libera o pagamento para o profissional</li>
<li>O profissional recebe o pagamento</li>
</ol>
<h3><strong>Fluxo Alternativo:</strong></h3>
<ol>
<li><strong>Serviço não realizado corretamente</strong>
<ol>
<li>No passo 4, o cliente discorda que o profissional finalizou o serviço.
<ol>
<li>Volta para o passo 1 do fluxo principal.</li>
</ol>
</li>
</ol>
</li>
<li><strong>Serviço não realizado</strong>
<ol>
<li>No passo 4, o cliente discorda que o profissional realizou o serviço.
<ol>
<li>O caso de uso é encerrado (falta de ação).</li>
</ol>
</li>
</ol>
</li>
</ol>
<!-- notionvc: ffdcc0a9-00c5-4d22-af0e-4aaac7a1141b --><!--EndFragment-->
</body>
</html>