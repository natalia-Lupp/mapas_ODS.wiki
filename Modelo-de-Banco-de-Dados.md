## Link para o video:
para ver o vídeo descrevendo os diagramas [Clique Aqui](https://youtu.be/HcEe97ibe-Y)

# Modelagem do Banco de Dados

A modelagem do banco de dados foi projetada para representar a relação entre **usuários**, **regras de acesso**, **consumos**, **itens de banheiro** e sua associação com **banheiros** e **prédios**. O objetivo é estruturar as informações de forma organizada, permitindo consultas para relatórios de uso, custos e permissões.

## Entidades e Relacionamentos

### **Usuários (users)**
Armazena os dados de cada usuário do sistema.  
- **Atributos principais**: `email`, `encrypted_password`, `is_active`, `last_login`, `name`.  
- **Relacionamentos**:  
  - Um usuário pode estar associado a diversas **regras de acesso** através da tabela `account_rules`.  
  - Um usuário também pode registrar diversos **consumos**.

### **Regras de Usuário (user_rules)**
Define os tipos de regras que podem ser atribuídas aos usuários.  
- **Atributos principais**: `rule_type`.  
- **Relacionamentos**:  
  - Relaciona-se com `users` por meio da tabela associativa `account_rules`.

### **Regras de Conta (account_rules)**
Tabela associativa para estabelecer o relacionamento **N:N** entre `users` e `user_rules`.  
- **Atributos principais**: `user_id`, `user_rule_id`.

### **Consumos (consumptions)**
Registra os consumos realizados em itens de banheiro por um usuário em uma data específica.  
- **Atributos principais**: `date`, `quantity`.  
- **Relacionamentos**:  
  - Associado a um `user`.  
  - Associado a um `bathroom_item`.  

### **Itens de Banheiro (bathroom_items)**
Representa os itens instalados em cada banheiro, como torneiras, vasos sanitários ou chuveiros.  
- **Atributos principais**: `bathroom_id`, `bathroom_item_type_id`.  
- **Relacionamentos**:  
  - Pertence a um `bathroom`.  
  - Relaciona-se a um `bathroom_item_type`.

### **Tipos de Itens de Banheiro (bathroom_item_types)**
Define os tipos de itens de banheiro e seus custos médios de consumo.  
- **Atributos principais**: `name`, `vendor_consumption_expenditure`.  
- **Relacionamentos**:  
  - Relaciona-se com `bathroom_items`.

### **Banheiros (bathrooms)**
Representa os banheiros presentes em cada prédio.  
- **Atributos principais**: `floor`, `image_url`.  
- **Relacionamentos**:  
  - Pertence a um `building`.  
  - Possui diversos `bathroom_items`.

### **Prédios (buildings)**
Entidade que agrupa os banheiros.  
- **Atributos principais**: `name`, `n_floors`.  
- **Relacionamentos**:  
  - Um prédio possui diversos `bathrooms`.

---

## Visão Geral dos Relacionamentos
- **Users ↔ User Rules**: relacionamento **N:N** via `account_rules`.  
- **Users ↔ Consumptions**: relacionamento **1:N**, onde um usuário pode registrar diversos consumos.  
- **Consumptions ↔ Bathroom Items**: relacionamento **1:N**, permitindo rastrear o consumo em um item específico.  
- **Buildings ↔ Bathrooms**: relacionamento **1:N**, um prédio pode conter diversos banheiros.  
- **Bathrooms ↔ Bathroom Items**: relacionamento **1:N**, cada banheiro pode possuir diversos itens.  
- **Bathroom Item Types ↔ Bathroom Items**: relacionamento **1:N**, onde um tipo de item pode estar presente em diversos banheiros.

---

Esse modelo permite gerenciar tanto os aspectos de **usuários e permissões**, quanto os de **consumo de recursos** nos banheiros, organizados por **prédios e andares**.  

## Modelo de banco de dados Relacional
<img width="1348" height="615" alt="image" src="https://github.com/natalia-Lupp/mapas_ODS/blob/@SamuelPatrickMeneses/36/wiki/updateDBDiagramOnWiki/.github/wiki/assets/mapaODSd.png?raw=true" />

