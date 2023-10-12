|| CSU007 - Avalia cadastro do profissional| 
|:-------------------:|:-----------------------:|
| Autores|   Profissional/Reparatur  |
| Sumario  |   Verificação dos dados cadastrados dos profissionais pela empresa.  |
| Pré-Condições  |   O profissional deve realizar o cadastro para que seja feito a confirmação da veracidade dos dados.  |
| Pós-Condições  |   O profissional é cadastrado no sistema e pode atuar.  |
| Ponto de Inclusão  |   Não há ponto de inclusão.  |
| Ponto de Extensão  |   Não há ponto de inclusão.  |


### Fluxo Principal: 
```
1. O profissional realiza o cadastro na plataforma e envia os dados e documentos necessários
2. A Reparatur recebe a solicitação de cadastro de profissionais
3. Avalia se os documentos são verídicos (certificados, instituição de ensino existe, etc)
4. Verifica se o profissional pode atuar nas categorias que ele selecionou que possuí experiência
5. A Reparatur confirma que todos os dados são verídicos e passaram na verificação
6. O profissional pode começar a atuar.
```

### **Fluxos Alternativos:**

- **Dados falsificados:**
```
 — No passo 3, se a verificação da Reparatur encontrar problemas com algum dos documentos ou sinais de falsificação.
    1. A empresa pede para que o profissional reenvie os arquivos problemáticos
    2. O profissional envia os arquivos
    3. volta para o passo 3 do fluxo.
        3.1 Se os dados ainda estiverem incorretos, pode-se ir ao passo 3 do fluxo.
    4. Caso de uso encerrado.
```

- **Profissional Inapto para realizar atividades selecionadas:**
```
 —  No passo 4, a empresa verifica se o profissional possui experiência ou formação naquilo que colocou para exercer. Caso não há experiência, o profissional não poderá atuar naquela atividade específica.
    1. Volta para o passo 1 do fluxo principal.
```

- **Profissional possui antecedentes criminais:**
```
 — No passo 5, se a empresa verificar que o profissional há antecedentes criminais, este não pode ser cadastrado.
    1. Caso de uso encerrado.
```