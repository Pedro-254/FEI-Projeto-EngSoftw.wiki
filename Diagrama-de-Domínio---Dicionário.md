![](https://github.com/Pedro-254/FEI-Projeto-EngSoftw/blob/main/Imagens/Diagrama%20de%20Dom%C3%ADnio/Diagrama%20de%20Dominio%20atualizado.png)

# Dicionário de Dados

### 1) Classe Reparatur

A Classe Reparatur é responsável por armazenar os ID's de Serviço e de Pagamento referentes à cada usuário.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| ID_Serviço      | ID único atrelado à cada serviço realizado              |
| ID_Pagamento    | ID único atrelado à cada pagamento do sistema           |


### 2) Classe Agendamento

A Classe Agendamento é responsavel por armazenar os dados de data e hora de serviços que serão ou foram efetuados.


|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| ID_Serviço      | ID único atrelado à cada serviço realizado |
| Hora            | Hora de agendamento do Serviço em questão | 
| Data            | Data de agendamento do Serviço em questão |


### 3) Classe Pagamento

A classe Pagamento é responsavel por armazenar informações dos pagamentos feitos pelos serviços.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| ID_Serviço      | ID único atrelado à cada serviço realizado              |
| ID_Pagamento    | ID único atrelado à cada pagamento do sistema           |

       
### 4) Classe Cliente 

A classe Cliente é responsavel por armazenar as informações pessoais dos clientes.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| ID_Usuario      | ID único atrelado à cada usuário   |
| Nome            | Nome completo do Cliente |
| RG              | Registro Geral do Cliente |
| CPF             | Número do cadastro de pessoa física do usuário |
| Email           | Email do Cliente |
| Telefone        | Telefone do Cliente |   
| Numero do Cartão| Número do cartão do Cliente |
| Validade        | Validade do cartão do Cliente |
| CVV             | Código de segurança do cartão do Cliente |


### 5) Classe Profissional

A classe Profissional é responsavel por armazenar as informações pessoais dos Profissionais.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| ID_Profissional      | ID único atrelado à cada profissional              |
| Nome            | Nome completo do Profissional |
| CNPJ            | CNPJ do Profissional |
| Email           | Email do Profissional |
| Telefone        | Telefone do Profissional |
| Banco           | Banco do Profissional |
| Agencia         | Número da Agência do Profissional |
| Conta           | Número da Conta do Profissional |
| Horários de disponibilidade | Horários de disponibilidade para realização de serviços do Profissional |
| Especialidades  | Especialidades de serviços que o Profissional atende |
| Avaliação       | Avaliações feitas pelos Clientes dos serviços prestados pelo profissional |


### 6) Classe Serviço

A classe Serviço é responsavel por armazenar as informações dos Serviços que foram ou serão efetuados.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| Data            | Data do Serviço efetuado |
| Status          | Status do serviço, que pode ser: Em orçamento, Cancelado, Agendado, Concluido.  |
| ID_Serviço      | ID único atrelado à cada serviço realizado              |
| ID_Profissional | ID único atrelado ao Profissional que realizara o serviço              |
| ID_Cliente      | ID único atrelado ao Cliente que solicitou o serviço              |

### 7) Classe Orçamento

A classe Orçamento é responsavel por armazenar as informações de orçamento realizadas pelo Profissional.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| Valor           | Valor do Serviço orçado pelo profissional              |
| ID_Serviço      | ID único atrelado à cada serviço realizado              |
| Observações | Observações do Serviço orçado pelo profissional              |


### 8) Classe Endereço

A classe Endereço é responsavel po armazenar as informações de localização dos Clientes.

|    Atributos    |                        Descrição                        |
|:---------------:|:-------------------------------------------------------:|
| ID_Usuario      | ID único atrelado à cada usuário                        |
| Estado          | Estado do Usuário |
| Cidade          | Cidade do Usuário |
| Bairro          | Bairro do Usuário |
| Rua             | Rua do Usuário |
| Numero          | Número da casa/apartamento do Usuário |
| Complemento     | Complemento do endereço do Usuário |


