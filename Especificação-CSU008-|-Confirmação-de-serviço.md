|| CSU008 - Confirmação de serviço| 
|:-------------------:|:-----------------------:|
| Atores|   Profissional  |
| Sumario  |   Confirma a realização do serviço feito pelo profissional.  |
| Pré-Condições  |   O cliente deve ter um serviço agendado  |
| Pós-Condições  |   O profissional recebe o valor combinado no orçamento.  |
| Ponto de Inclusão  |   Não há ponto de inclusão.  |
| Ponto de Extensão  |   Não há ponto de inclusão.  |


### Fluxo Principal: 
```
1. A Reparatur solicita que o profissional confirme que finalizou o trabalho.
2. O cliente recebe o pedido de confirmação do trabalho da Reparatur.
3. O cliente confirma que o serviço foi finalizado sem problemas
4. A Reparatur recebe a confirmação dupla
5. A Reparatur libera o pagamento para o profissional.
```

### **Fluxos Alternativos:**

- **Serviço não realizado corretamente**
``` 
— No passo 2, o cliente discorda que o profissional finalizou o serviço.
        1. Inicia o caso de uso CSU009 (Suporte).
```


