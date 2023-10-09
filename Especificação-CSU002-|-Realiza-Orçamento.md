| | CSU002 - Realiza Orçamento| 
|:-------------------:|:-----------------------:|
| Autores|   Cliente/Profissional  |
| Sumario  |   Realiza o orçamento do Serviço que foi proposto pelo Cliente.  |
| Pré-Condições  |   Antes de criar um orçamento, a Reparatur deve exibir a página de serviço, evidenciando o serviço que será efetuado e requisitando o valor e o tempo necessários para a realização do serviço.  |
| Pós-Condições  |   O sistema da reparatur armazena os detalhes no banco de dados e notifica o cliente do orçamento, mantendo um registro para consulta futura.  |
| Ponto de Inclusão  |   Nenhum  |
| Ponto de Extensão  |   Nenhum  |


### Fluxo Principal: 
```
1. O caso de uso começa quando o ator seleciona a opção de criar um novo orçamento no sistema.
2. O sistema exibe um formulário de criação de orçamento, no qual o ator pode preencher os seguintes campos:
    - Valor do orçamento
    - Data do serviço
    - Lista de produtos ou serviços a serem incluídos no orçamento (com quantidade, descrição e preço unitário)
    - Observações (opcional)
3. O ator preenche as informações necessárias e confirma a criação do orçamento.
4. O sistema valida os dados inseridos pelo ator.
5. Se os dados estiverem corretos, o sistema registra o novo orçamento no sistema, atribui um número único de identificação e envia uma confirmação ao ator.
6. O ator pode revisar o orçamento criado e optar por:
    - Imprimir o orçamento.
    - Realizar alterações no orçamento (editar produtos, adicionar observações, etc.).
7. O caso de uso é encerrado.
```

### **Fluxos Alternativos:**

- **Dados Inválidos:**
```
    - No passo 4, se o sistema encontrar dados inválidos ou ausentes no formulário.
        1. Sistema exibe mensagem de erro.
        2. Retorna ao passo 3 do fluxo principal.
```

- **Cancelar Orçamento:**
```
    - O ator pode optar por cancelar a criação do orçamento a qualquer momento.
        1. Caso de uso é encerrado
```

- **Editar Orçamento:**
```
    - Após a criação do orçamento, o ator pode optar por editar os detalhes do orçamento.
        - 1. Retorna ao passo 3 do fluxo principal.
```

### Fluxo de Exceção 1: Dados Inválidos no Formulário
```
1. Se o sistema encontrar dados inválidos ou ausentes no formulário preenchido pelo ator, ele exibirá uma mensagem de erro informando os campos que precisam ser corrigidos.
2. O ator retorna ao passo 2 do fluxo principal.
```

### Fluxo de Exceção 2: Cancelamento do Orçamento 
```
1. A qualquer momento durante o processo de criação do orçamento, o ator pode decidir cancelar a operação.
2. O sistema confirma a intenção do ator de cancelar o orçamento.
3. O orçamento é descartado.
4. O caso de uso é encerrado.
```

### Fluxo de Exceção 3: Edição do Orçamento 
```
1. Após a criação do orçamento, o ator pode optar por editar os detalhes do orçamento, como adicionar, remover ou editar produtos ou serviços.
2. O sistema permite que o ator faça as edições necessárias.
3. Após as edições, o ator confirma as alterações.
4. Retorna ao passo 4 do fluxo principal.
```