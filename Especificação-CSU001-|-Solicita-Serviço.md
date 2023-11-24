| | CSU001 - Solicita Serviço| 
|:-------------------:|:-----------------------:|
| Autores|   Cliente  |
| Sumario  |   Solicita serviço com as devidas especificações do problema.  |
| Pré-Condições  |   Os profissionais devem estar previamente cadastrados no sistemas e o cliente deve estar autenticado. O cliente deve fornecer  uma solicitação com a descrição detalhada do serviço.  |
| Pós-Condições  |   o sistema da Reparatur deve armazenar as informações da solicitação, notificar o cliente e o prestador de serviço.  |
| Ponto de Inclusão  |   Nenhum  |
| Ponto de Extensão  |   Nenhum  |


### Fluxo Principal: 
```
1. O sistema apresenta ao cliente uma lista de serviços disponíveis
2. O cliente seleciona um profissional 
3. O sistema exibe o profissional selecionado pelo cliente
4. O cliente realiza a solicitação de orçamento com o profissional selecionado
5. O sistema exibe o formulário de solicitação a ser preenchido pelo cliente com a descrição do serviço/problema
6. O cliente envia uma solicitação com a descrição detalhada do serviço/problema
7. O sistema registra a solicitação de serviço, gerando um número de solicitação único
8. O sistema fornece uma confirmação ao cliente, informando que a solicitação foi registrada com sucesso.
9. O caso de uso é concluído.
```

### **Fluxos Alternativos:**

- **Cancelar solicitação:**
```
    - O ator pode optar por cancelar a solicitação de serviço a qualquer momento.
        1. Caso de uso é encerrado
```


### Fluxo de Exceção
```
N/A
```