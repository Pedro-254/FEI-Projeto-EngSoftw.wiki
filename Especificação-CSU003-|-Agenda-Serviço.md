| | CSU003 - Agenda Serviço| 
|:-------------------:|:-----------------------:|
| Atores|   Cliente/Profissional |
| Sumario  |   Realiza o agendamento do Serviço que foi proposto pelo Cliente. |
| Pré-Condições  | O cliente possui um método de pagamento válido no sistema. |
| Pós-Condições  |  O serviço é agendado com sucesso e armazenado no sistema. O cliente recebe uma confirmação do agendamento. O funcionário recebe a notificação do agendamento.  |
| Ponto de Inclusão  |   Nenhum  |
| Ponto de Extensão  |   Nenhum  |


### Fluxo Principal: 
```
1. O cliente seleciona a opção de orçamentos.
2. O sistema exibe uma lista de orçamentos disponíveis.
3. O cliente seleciona o serviço desejado.
4. O sistema exibe os detalhes do orçamento.
5. O cliente seleciona a opção de agendar serviço.
6. O sistema exibe a disponibilidade de dias para o serviço escolhido.
7. O cliente seleciona um ou mais dias disponíveis.
8. O sistema exibe a disponibilidade de horários para o serviço escolhido.
9. O cliente seleciona um ou mais horários disponíveis.
10. O sistema solicita a confirmação do agendamento.
11. O cliente confirma o agendamento.
12. O sistema registra o agendamento.
13. O sistema envia uma notificação de confirmação para o cliente.
14. O caso de uso é encerrado.
```

### **Fluxos Alternativos:**

- **Cancelar Agendamento:**
```
- No passo 4, se não houver horários disponíveis para o serviço escolhido.
    1.  O cliente pode optar por cancelar o processo de agendamento.
    2.  Caso de uso é encerrado
- No passo 7, se o cliente não confirmar o agendamento,
    1. O processo é cancelado.
    2. Caso de uso é encerrado
```

### Fluxo de Exceção 1 - Horário Indisponível: 
```
1. Sistema exibe uma mensagem de erro informando ao usuário que o horário escolhido não está disponível.
2. Retorna ao passo 4.
```

### Fluxo de Exceção 2 - Editar Agendamento: 
```
1. O usuário acessa sua lista de agendamentos previamente realizados no sistema.
2. O sistema exibe a lista de agendamentos do usuário.
3. O usuário seleciona o agendamento que deseja editar.
4. O sistema exibe os detalhes do agendamento selecionado, incluindo informações como serviço, data e horário.
5. O usuário seleciona a opção de editar o agendamento.
6. O sistema permite que o usuário faça as seguintes edições:
   a. Editar a data e/ou horário do agendamento.
   b. Alterar quaisquer outras informações relevantes do agendamento.
7. O usuário realiza as edições desejadas.
8. O sistema verifica a disponibilidade do novo horário (se a data e/ou horário foi editado).
9. Se o novo horário estiver disponível, o sistema confirma as edições e atualiza o agendamento no banco de dados.
10. O sistema exibe uma confirmação das edições ao usuário.
11. Caso o novo horário não esteja disponível, o sistema exibe uma mensagem de erro informando ao usuário que o novo horário escolhido não está disponível.
12. Retorna ao passo 7.
```