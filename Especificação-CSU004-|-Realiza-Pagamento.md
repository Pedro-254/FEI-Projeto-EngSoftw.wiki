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
1. Após definido o orçamento, o cliente realiza o pagamento, e o valor é retido pela empresa intermediária.
2. O sistema confirma o agendamento e envia uma notificação ao cliente e ao prestador de serviços.
3. O prestador de serviços realiza o serviço na data agendada.
4. Após a conclusão bem-sucedida do serviço, o prestador de serviços informa ao sistema.
5. O sistema libera o pagamento retido para o prestador de serviços.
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
