# Salesforce-intelligent-customer-management-Part-1
Solução Salesforce para gestão inteligente de clientes e vendas, com automação de classificação, objeto personalizado Rental e notificações automáticas utilizando Flow.



## 📘 Guia Prático de Implementação – Parte 1 | 

<BR>


## 📌 1️⃣ Contexto do Desafio

A EveryDrive é uma locadora de veículos que realizava o cadastro de clientes de forma manual, dificultando:

- A visualização da carteira de clientes  
- O acompanhamento dos vendedores  
- A análise de indicadores estratégicos  
- A classificação dos clientes  

O objetivo deste desafio foi implementar uma solução no Salesforce para:

- Melhorar o cadastro e visualização dos clientes  
- Criar indicadores para acompanhamento da equipe comercial  
- Automatizar processos para reduzir tarefas manuais  
- Destacar clientes conforme sua classificação  

---

## 📌 2️⃣ Utilização de Objetos Padrão

### Passo 1 – Utilizar Account e Contact

Acesse:

Setup → Object Manager

Utilize os objetos padrão:

- **Account** → Representa o cliente  
- **Contact** → Representa os contatos vinculados ao cliente  

Não foi criado objeto customizado para cliente, pois o desafio exigia o uso de objetos padrão.

---

## 📌 3️⃣ Criação de Campos Personalizados no Account

### Passo 2 – Criar campo `Customer_Type__c`

1. Setup → Object Manager → Account  
2. Fields & Relationships → New  
3. Tipo: Picklist  
4. Field Label: Customer Type  
5. Field API Name: `Customer_Type__c`  
6. Valores:
   - Bronze  
   - Silver  
   - Gold  

Salvar.

---

### Passo 3 – Criar campo `Number_of_Rentals__c`

- Tipo: Number  
- Field Label: Number of Rentals  
- Field API Name: `Number_of_Rentals__c`  

Salvar.

---

### Passo 4 – Criar campo `Total_Amount_Spent__c`

- Tipo: Currency  
- Field Label: Total Amount Spent  
- Field API Name: `Total_Amount_Spent__c`  

Salvar.

---

### Passo 5 – Criar campo `Sales_Representative`

Criar campo responsável por vincular o cliente ao vendedor.

Configuração do campo:

- Field Label: Sales Representative  
- Field API Name: `Sales_Representative__c`  
- Tipo: Lookup  
- Relacionado a: User  

Esse campo permite associar cada cliente ao vendedor responsável, possibilitando o envio de notificações e o acompanhamento da carteira.

---

## 📌 4️⃣ Criação do Objeto Customizado Rental

### Passo 6 – Criar Objeto `Rental`

1. Setup → Object Manager → Create → Custom Object  
2. Label: Rental  
3. Plural Label: Rentals  
4. Marcar: Allow Reports  
5. Salvar  

---

### Passo 7 – Criar Campos no Objeto `Rental`

Criar os seguintes campos:

#### `Rental_Value__c`
- Tipo: Currency  
- Field Label: Rental Value  

#### `Start_Date__c`
- Tipo: Date  
- Field Label: Start Date  

#### `End_Date__c`
- Tipo: Date  
- Field Label: End Date  

#### `Status__c`
- Tipo: Picklist  
- Field Label: Status  
- Valores:
  - Planned  
  - In Progress  
  - Completed  
  - Cancelled  

Salvar todos os campos.

---

## 📌 5️⃣ Criação da Automação com Flow

### Passo 8 – Criar Record-Triggered Flow

1. Setup → Flows → New Flow  
2. Selecionar: Record-Triggered Flow  
3. Objeto: Account  
4. Trigger: When record is updated  
5. Executar quando `Total_Amount_Spent__c` for alterado  

---

### Passo 9 – Criar Lógica de Classificação

Adicionar elemento Decision com três caminhos:

#### Bronze
Se `Total_Amount_Spent__c` ≤ 5000  

#### Silver
Se `Total_Amount_Spent__c` entre 5001 e 15000  

#### Gold
Se `Total_Amount_Spent__c` > 15000  

---

### Passo 10 – Atualizar Campo `Customer_Type__c`

Para cada caminho:

Adicionar elemento Update Records

Atualizar o campo:

`Customer_Type__c`

Conforme a regra correspondente:
- Bronze  
- Silver  
- Gold  

---

## 📌 6️⃣ Notificação para Cliente Gold

### Passo 11 – Adicionar ação de Notificação

No caminho Gold:

1. Adicionar elemento Action  
2. Selecionar: Send Custom Notification  
3. Destinatário: `Sales_Representative__c`  
4. Mensagem:

"O cliente {!Account.Name} foi promovido para Gold."

Essa automação garante que o vendedor seja informado em tempo real sobre clientes estratégicos.

---

## 📌 7️⃣ Ativação e Testes

### Passo 12 – Ativar o Flow

1. Clique em Activate  
2. Atualize o campo `Total_Amount_Spent__c` em um cliente  
3. Verifique se:

- O campo `Customer_Type__c` é atualizado automaticamente  
- A notificação é enviada ao Sales Representative  

---

## 🎯 Resultado Final

A solução implementada permite:

- Classificação automática de clientes  
- Monitoramento do valor total gasto  
- Identificação de clientes de alto valor  
- Notificação automática para a equipe comercial  
- Melhor gestão da carteira de vendas  
- Redução de tarefas manuais  

---

## Salesforce Enthusiast

<table><tr><td align="center"><a href="https://github.com/YastraI"><img src="https://avatars.githubusercontent.com/u/202795044?s=400&u=bc7ce874d957bf96f88d14fecd89c6a7fcd8c513&v=4" width="100px;" alt="Yasmin Hossein"/><br /><sub><b>Yasmin Hossein</b></sub></a></td></tr></table>

