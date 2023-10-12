| | CSU002 - Realiza Orçamento| 
|:-------------------:|:-----------------------:|
| Autores|   Cliente  |
| Sumario  |   O cliente avalia o serviço prestado.  |
| Pré-Condições  |   O serviço deve ter sido concluído e confirmado pelo profissional.  |
| Pós-Condições  |   A avaliação do serviço é registrada no sistema. Outros clientes podem visualizar a avaliação.  |
| Ponto de Inclusão  |   Nenhum  |
| Ponto de Extensão  |   Nenhum  |


### Fluxo Principal: 
```
1. Após a finalização do serviço, o cliente tem a opção de avaliá-lo
2. O cliente acessa a seção de avaliação na plataforma
3. O sistema apresenta uma lista de serviços prestados recentemente que podem ser avaliados
4. O cliente seleciona o serviço que deseja avaliar
5. O cliente preenche os campos de avaliação
6. O sistema registra a avaliação no sistema e a associa ao serviço prestado
7. A avaliação fica disponível no perfil do profissional
8. O caso de uso é encerrado.
```

### **Fluxos Alternativos:**

- **Dados Inválidos:**
```
    - No passo 3, se o cliente não tiver serviços recentes para avaliar.
        1. Sistema notifica o cliente de que não há serviços disponíveis para avaliação.
        2. Caso de uso é encerrado.
```

- **Sem Avaliação**
```
    - O clinete pode optar por não fornecer uma avaliação.
        1. Caso de uso é encerrado
```

### Fluxo de Exceção 1: Dados Inválidos no Formulário
```
N/A
```
