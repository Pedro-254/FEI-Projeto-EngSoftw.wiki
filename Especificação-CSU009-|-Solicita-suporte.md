
|| CSU009 - Solicita suporte | 
|:-------------------:|:-----------------------:|
| Atores|  Cliente  |
| Sumário | Atendimento via suporte aos clientes em caso de problemas com os serviços ou com os profissionais  |
| Pré-Condições | Cliente discorda da finalização do serviço ou o serviço não foi iniciado (profissional ausente)  |
| Pós-Condições | O cliente tem seu problema resolvido  |
| Ponto de Inclusão  |   Não há ponto de inclusão.  |
| Ponto de Extensão  |   Não há ponto de inclusão.  |


### Fluxo Principal: 
```
1. O cliente abre uma reclamação com a Reparatur
2. O cliente especifica qual foi o problema, envia fotos e vídeos
3. A Reparatur recebe a reclamação e decide como atuar
4. A Reparatur entra em contato com o profissional para remarcar o serviço
5. A Reparatur remarca o serviço
6. A Reparatur confirma a finalização do serviço com o profissional de acordo com a reclamação do cliente
7. A Reparatur questiona ao cliente se o problema foi resolvido
8. O cliente concorda que o problema foi resolvido
9. A Reparatur libera o pagamento para o profissional.
```

### **Fluxos Alternativos:**

- **Serviço ainda não realizado corretamente**
```
 — No passo 8, o cliente discorda que o profissional finalizou o serviço.
        1. A Reparatur analisa o caso para entender o que aconteceu
        2. A Reparatur não libera o pagamento para o profissional e este recebe um aviso em seu cadastro.
```
- **Profissional discorda que o serviço não foi realizado (má fé do cliente)**
```
 — No passo 4, o profissional alega má fé do cliente
        1. A Reparatur analisa o caso para entender o que aconteceu.
        2. A Reparatur confirma má fé do cliente
        3. A Reparatur libera o pagamento para o profissional
        4. O cliente recebe um aviso em seu cadastro.
```