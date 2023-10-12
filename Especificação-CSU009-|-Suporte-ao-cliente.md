
|| CSU009 - Suporte ao Cliente | 
|:-------------------:|:-----------------------:|
| Autores|   Profissional/Reparatur/Cliente  |
| Sumário | Atendimento via suporte aos clientes em caso de problemas com os serviços ou com os profissionais  |
| Pré-Condições | O cliente deve entrar em contato via chat ou abrir um ticket para que a Reparatur resolva um problema.  |
| Pós-Condições | O cliente tem seu problema resolvido  |
| Ponto de Inclusão  |   Não há ponto de inclusão.  |
| Ponto de Extensão  |   Não há ponto de inclusão.  |


### Fluxo Principal: 
```
1. O cliente abre uma reclamação com a Reparatur
2. O cliente especifica qual foi o problema, envia fotos e vídeos
3. A Reparatur recebe a reclamação e decide como atuar
4. A empresa entra em contato com o profissional para remarcar o serviço
5. O profissional remarca o serviço
6. O profissional refaz ou termina o serviço de acordo com a reclamação do cliente
7. A empresa questiona ao cliente se o problema foi resolvido
8. O cliente concorda que o problema foi resolvido
9. O profissional recebe o pagamento
```

### **Fluxos Alternativos:**

- **Serviço ainda não realizado corretamente**
```
 — No passo 8, o cliente discorda que o profissional finalizou o serviço.
        1. O profissional pode abrir uma contra reclamação
        2. A Reparatur analisa o caso para entender o que aconteceu
        3. O profissional não recebe o pagamento e recebe um aviso em seu cadastro
        4. O caso de uso é encerrado
```
- **Profissional discorda que o serviço não foi realizado (ma fé do cliente)**
```
 — No passo 4, o profissional alega má fé do cliente
        1. A Reparatur analisa o caso para entender o que aconteceu.
        2. A empresa confirma má fé do cliente
        3. O pagamento é liberado ao profissional
        4. O cliente recebe um aviso em seu cadastro
        5. O caso de uso é encerrado
```