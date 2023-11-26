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
1. O cliente seleciona a lista de profissionais no menu
2. O sistema apresenta ao cliente uma lista de profissionais disponíveis
3. O cliente seleciona um profissional
4. O sistema exibe o profissional selecionado pelo cliente
5. O cliente contrata o profissional selecionado
6. O sistema exibe o formulário de solicitação de orçamento a ser preenchido pelo cliente com a descrição do serviço/problema
7. O cliente fornece mídias e uma descrição detalhada do serviço/problema
8. O sistema registra a solicitação de serviço, gerando um número de solicitação único
9. O sistema fornece uma confirmação ao cliente, informando que a solicitação foi registrada com sucesso.
10. O caso de uso é encerrado.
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