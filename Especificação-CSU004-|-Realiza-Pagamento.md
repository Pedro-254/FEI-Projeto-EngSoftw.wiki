| | CSU004 - Realiza Pagamento| 
|:-------------------:|:-----------------------:|
| Autores|   Cliente/Reparatur  |
| Sumario  |   Realiza pagamento do serviço prestado.  |
| Pré-Condições  |   O cliente deve ter aceitado o orçamento e deve possuir forma de pagamento cadastrada.  A Reparatur está autorizada a reter pagamentos até a conclusão do serviço.  |
| Pós-Condições  |   O pagamento é retido pela Reparatur e o serviço de manutenção é executado conforme agendado. O pagamento é liberado para o prestador do serviço após a conclusão bem-sucedida do serviço.  |
| Ponto de Inclusão  |   Nenhum  |
| Ponto de Extensão  |   Nenhum  |


### Fluxo Principal: 
```
1. O cliente aceita o orçamento.
2. O sistema exibe um formulário com as informações do meio de pagamento 
3. O cliente preenche as informações e realiza o pagamento
4. O sistema confere, valida e registra as informações do pagamento.
5. O sistema confirma o pagamento
6. O caso de uso é encerrado.
```

### **Fluxos Alternativos:**

- **Cancelar Agendamento :**
```
    - No passo 2, se o cliente decide cancelar o agendamento o sistema estorna o pagamento.
        1. Caso de uso é encerrado
```

### Fluxo de Exceção 
```
N/A
```
