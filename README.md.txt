# 🛒 Modelagem de Banco de Dados - E-commerce

## 📋 Descrição do Projeto
Este projeto implementa a modelagem lógica de um banco de dados para um sistema de e-commerce, atendendo aos requisitos do desafio de modelagem conceitual para banco de dados.

## 🎯 Objetivo do Desafio
Replicar a modelagem do projeto lógico de banco de dados para o cenário de e-commerce, aplicando refinamentos como:
- Cliente PJ e PF (uma conta não pode ter ambas as informações)
- Múltiplas formas de pagamento
- Sistema de entrega com status e código de rastreio

## 🗃️ Esquema Lógico do Banco de Dados

### Entidades Principais:
- **Cliente** - Entidade principal com tipos PF/PJ
- **Cliente_PF** - Dados específicos de Pessoa Física
- **Cliente_PJ** - Dados específicos de Pessoa Jurídica  
- **Produto** - Catálogo de produtos
- **Fornecedor** - Empresas fornecedoras
- **Estoque** - Controle de inventário
- **Pedido** - Registro de pedidos
- **Pagamento** - Múltiplas formas de pagamento
- **Entrega** - Rastreamento de entregas

### Tabelas de Relacionamento:
- **Fornece** - Relação Produto-Fornecedor
- **Produto_Estoque** - Relação Produto-Estoque
- **Produto_Pedido** - Relação Produto-Pedido

## 🔗 Relacionamentos
- 1:1 entre Cliente e Cliente_PF/Cliente_PJ
- 1:N entre Cliente e Pedido
- 1:N entre Pedido e Pagamento
- 1:1 entre Pedido e Entrega
- N:M entre Produto e Fornecedor (via Fornece)
- N:M entre Produto e Estoque (via Produto_Estoque)
- N:M entre Produto e Pedido (via Produto_Pedido)

## 📊 Queries Implementadas

### 1. Recuperações Simples com SELECT
- Listagem de clientes e produtos

### 2. Filtros com WHERE  
- Clientes por tipo (PF/PJ)
- Produtos por categoria
- Pedidos por status

### 3. Atributos Derivados
- Cálculo de preços com desconto
- Classificação de produtos por faixa de preço
- Totais de pedidos com frete

### 4. Ordenações com ORDER BY
- Produtos por valor
- Clientes por data de cadastro
- Pedidos por status e data

### 5. Filtros de Grupo com HAVING
- Categorias com valor médio superior
- Clientes com múltiplos pedidos

### 6. Junções Complexas
- Pedidos por cliente com totais
- Relação produto-fornecedor-estoque
- Análise de vendas por categoria
- Métodos de pagamento mais populares

## ❓ Perguntas Respondidas pelas Queries

1. **Quantos pedidos foram feitos por cada cliente?**
2. **Algum vendedor também é fornecedor?**
3. **Relação de produtos, fornecedores e estoques**
4. **Relação de nomes dos fornecedores e nomes dos produtos**
5. **Quais os métodos de pagamento mais utilizados?**
6. **Qual o faturamento por categoria de produto?**

## 🚀 Como Executar

### Pré-requisitos
- MySQL Server
- MySQL Workbench (opcional)

### Execução
1. Execute `01_database_schema.sql` para criar o banco e tabelas
2. Execute `02_queries_analysis.sql` para testar as consultas

## 📁 Estrutura de Arquivos