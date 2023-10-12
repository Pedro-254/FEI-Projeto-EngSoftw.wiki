|| CSU008 - Liberação do pagamento| 
|:-------------------:|:-----------------------:|
| Autores|   Profissional/Reparatur/Cliente  |
| Sumario  |   Liberação do pagamento pela Reparatur para o profissional.  |
| Pré-Condições  |   O cliente deve confirmar que o serviço foi executado como o planejado e que não houveram divergências no trabalho.  |
| Pós-Condições  |   O profissional é cadastrado no sistema e pode atuar.  |
| Ponto de Inclusão  |   Não há ponto de inclusão.  |
| Ponto de Extensão  |   Não há ponto de inclusão.  |


### Fluxo Principal: 
```
1. O profissional executa o serviço
2. O profissional finaliza o serviço
3. O profissional confirma à Reparatur que finalizou o trabalho
4. O cliente recebe o pedido de confirmação da Reparatur, para entender se o serviço foi realizado conforme o esperado
5. O cliente confirma que o serviço foi finalizado sem problemas
6. A Reparatur recebe a confirmação dupla
7. A empresa libera o pagamento para o profissional
8. O profissional recebe o pagamento
```

### **Fluxos Alternativos:**

- **Serviço não realizado corretamente**
``` 
— No passo 4, o cliente discorda que o profissional finalizou o serviço.
        1. Volta para o passo 1 do fluxo principal.
```
- **Serviço não realizado**
```
—  No passo 4, o cliente discorda que o profissional realizou o serviço.
        1. O profissional recebe um ponto negativo na reputação
        2. O caso de uso é encerrado.
```


