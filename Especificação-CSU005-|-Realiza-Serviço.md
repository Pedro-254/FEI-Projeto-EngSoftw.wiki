| | CSU005 - Realiza Serviço| 
|:-------------------:|:-----------------------:|
| Atores |  Cliente/Profissional  |
| Sumario  | Este caso de uso descreve o processo pelo qual um cliente recebe o profissional para realizar os serviços solicitados em sua casa ou empresa.   |
| Pré-Condições  | O profissional deve estar disponível para a realização do serviço. O cliente ou local deve estar disponível para a realização do serviço. |
| Pós-Condições  |  O registro do serviço é mantido no sistema. O profissional de manutenção recebe o pagamento pelos serviços prestados  |
| Ponto de Inclusão  |   Nenhum  |
| Ponto de Extensão  |   Nenhum  |


### Fluxo Principal: 
```
1. O profissional de manutenção é notificado sobre o serviço agendado.
2. O profissional de manutenção chega à residência do cliente no horário agendado.
3. O profissional realiza os serviços de manutenção conforme as instruções do cliente.
4. Após a conclusão dos serviços, o profissional informa o cliente e solicita a aprovação do trabalho.
5. O cliente inspeciona o trabalho realizado e avalia conforme sua satisfação.
6. O sistema libera o pagamento pelo serviço efetuado anteriormente pelo cliente.
7. O registro do serviço é atualizado no sistema, incluindo os detalhes do trabalho realizado, o valor pago e a data da transação.
8. O caso de uso é encerrado.
```

### **Fluxos Alternativos:**

- **Profissional Indisponível:**
```
- No passo 1, se o profissional de manutenção não estiver disponível na data e hora especificadas:
    1. O sistema notifica o cliente de que o profissional não está disponível na data desejada.
    2. O cliente pode optar por selecionar outra data e hora disponível ou cancelar a solicitação.
    3. Caso de uso é encerrado.
```

- **Cliente Insatisfeito:**
```
- No passo 5, se o cliente não estiver satisfeito com o trabalho realizado:
    1. O cliente informa ao profissional sobre as questões ou problemas encontrados.
    2. O profissional faz as correções necessárias ou ajustes no serviço.
    3. O cliente inspeciona o trabalho e aprova se estiver satisfeito com as correções.
    4. Retorna ao passo 6 do fluxo principal.

- No passo 5, se o cliente não estiver satisfeito com o trabalho realizado e não deseja correções:
    1. O cliente informa ao sistema sobre as questões ou problemas encontrados.
    2. O sistema analisa as reclamações do cliente.
    3. O sistema confirma as reclamações do cliente.
    4. O sistema estorna o valor do serviço ao cliente.
    5. O caso de uso é encerrado.
```

### Fluxo de Exceção 1: Profissional não disponível após confirmação

- Se, após a confirmação da reserva, o profissional de manutenção não estiver disponível devido a circunstâncias imprevistas (por exemplo, emergência pessoal, avaria do veículo):

```
1. O sistema notifica imediatamente o cliente sobre a situação.
2. O sistema oferece ao cliente a opção de reagendar o serviço com outro profissional disponível ou cancelar a solicitação.
3. Se o cliente optar por reagendar, o sistema exibe uma lista de profissionais disponíveis em datas alternativas.
4. O cliente seleciona um profissional disponível e confirma a nova reserva.
5. Caso de uso é encerrado.
```