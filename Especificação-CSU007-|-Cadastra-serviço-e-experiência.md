|| CSU007 - Cadastra serviço e experiência | 
|:-------------------:|:-----------------------:|
| Ator |   Profissional  |
| Sumario  |   Realiza cadastro de um serviço ofertado e comprova formação e experiência  |
| Pré-Condições  |  O profissional deve ter uma conta registrada.  |
| Pós-Condições  |   O profissional é listado no sistema de acordo com seu serviço e pode atuar.  |
| Ponto de Inclusão  |   Não há ponto de inclusão.  |
| Ponto de Extensão  |   Não há ponto de inclusão.  |


### Fluxo Principal: 
```
1. O profissional envia os dados e solicita o cadastro de um serviço/mão de obra
2. A Reparatur avalia se os documentos são verídicos (certificados, instituição de ensino existe, etc)
3. A Reparatur verifica se o profissional pode atuar nas categorias que selecionou que possuí experiência
4. A Reparatur informa a confirmação do cadastro de serviço do profissional.
```

### **Fluxos Alternativos:**

- **Dados falsificados:**
```
 — No passo 2, se a verificação do sistema encontrar problemas com algum dos documentos ou sinais de falsificação:
    1. A Reparatur pede para que o profissional reenvie os arquivos problemáticos
    2. O profissional reenvia os arquivos
    3. volta para o passo 1 do fluxo principal.
```

- **Profissional inapto para realizar as atividades selecionadas:**
```
 —  No passo 3, o sistema verifica se o profissional possui experiência ou formação naquilo que colocou para exercer. Caso não haja experiência, o profissional não poderá atuar naquela atividade específica.
    1. A Reparatur informa o porquê de ele não estar apto para realizar uma das atividades selecionadas.
```

- **Profissional possui antecedentes criminais:**
```
 — No passo 5, se a empresa verificar que o profissional há antecedentes criminais, este não pode ser cadastrado.
    1. A Reparatur informa o porquê de ele não estar apto para ser cadastrado.
```