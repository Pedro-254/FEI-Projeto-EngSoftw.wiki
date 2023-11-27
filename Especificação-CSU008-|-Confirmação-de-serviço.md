|| CSU008 - Confirmação de serviço| 
|:-------------------:|:-----------------------:|
| Atores|   Profissional  |
| Sumario  |   Confirma a realização do serviço feito pelo profissional.  |
| Pré-Condições  |   O profissional deve ter um serviço agendado  |
| Pós-Condições  |   O profissional recebe o valor combinado no orçamento.  |
| Ponto de Inclusão  |   Não há ponto de inclusão.  |
| Ponto de Extensão  |   Não há ponto de inclusão.  |


### Fluxo Principal: 
```
1. O profissional confirma à Reparatur que finalizou o trabalho.
2. A Reparatur solicita ao cliente que confirme que o serviço foi finalizado
3. A Reparatur recebe a confirmação do cliente
4. A Reparatur recebe a confirmação dupla
5. A Reparatur libera o pagamento para o profissional.
```

### **Fluxos Alternativos:**

- **Serviço não realizado corretamente**
``` 
— No passo 2, a Reparatur recebe uma negação.
        1. Inicia o caso de uso CSU009 (Suporte).
```
