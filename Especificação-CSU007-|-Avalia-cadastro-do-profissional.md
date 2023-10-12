<html><body>
<!--StartFragment-->

Atores | Profissional/Reparatur (empresa)
-- | --
Sumário | Verificação dos dados cadastrados dos profissionais pela empresa.
Pré-Condições | O profissional deve realizar o cadastro para que seja feito a confirmação da veracidade dos dados.
Pós-Condições | O profissional é cadastrado no sistema e pode atuar.
Ponto de Inclusão | Não há ponto de inclusão.
Ponto de Extensão | Não há ponto de extensão.


<h3>Fluxo Principal:</h3>
<ol>
<li>O profissional realiza o cadastro na plataforma e envia os dados e documentos necessários</li>
<li>A Reparatur recebe a solicitação de cadastro de profissionais</li>
<li>Avalia se os documentos são verídicos (certificados, instituição de ensino existe, etc)</li>
<li>Verifica se o profissional pode atuar nas categorias que ele selecionou que possuí experiência</li>
<li>A Reparatur confirma que todos os dados são verídicos e passaram na verificação</li>
<li>O profissional pode começar a atuar.</li>
</ol>
<h3><strong>Fluxo Alternativo:</strong></h3>
<ol>
<li><strong>Dados falsificados:</strong>
<ol>
<li>No passo 3, se a verificação da Reparatur encontrar problemas com algum dos documentos ou sinais de falsificação.
<ol>
<li>A empresa pede para que o profissional reenvie os arquivos problemáticos</li>
<li>O profissional envia os arquivos</li>
<li>volta para o passo 3 do fluxo.
<ol>
<li>Se os dados ainda estiverem incorretos, pode-se ir ao passo 3 do fluxo.</li>
</ol>
</li>
<li>Caso de uso encerrado.</li>
</ol>
</li>
</ol>
</li>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>O profissional não está apto para realizar as atividades que ele selecionou</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>
<ol>
<li>No passo 4, a empresa verifica se o profissional possui experiência ou formação naquilo que colocou para exercer. Caso não há experiência, o profissional não poderá atuar naquela atividade específica.
<ol>
<li>Volta para o passo 1 do fluxo principal.</li>
</ol>
</li>
</ol>
</li>
<li><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>O profissional possui antecedentes criminais</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong>
<ol>
<li>No passo 5, se a empresa verificar que o profissional há antecedentes criminais, este não pode ser cadastrado.
<ol>
<li>Caso de uso encerrado.</li>
</ol>
</li>
</ol>
</li>
</ol>
<!-- notionvc: 75f4b58a-837d-41f6-b74a-9e3fa51d97b3 --><!--EndFragment-->
</body>
</html>