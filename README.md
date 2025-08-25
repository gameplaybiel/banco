# 🏦 Sistema Bancário em Java

Este é um projeto desenvolvido em **Java** que simula um sistema bancário completo, permitindo operações como **criação de contas**, **depósitos**, **saques** e **transferências** entre contas.

---

## 📌 Objetivo do Projeto
O objetivo deste projeto é praticar conceitos de **Programação Orientada a Objetos (POO)** e boas práticas em Java, como:

- Criação de classes e objetos
- Encapsulamento
- Construtores
- Métodos de classe
- Listas (`ArrayList`) para armazenamento dinâmico de contas
- Formatação de datas e valores monetários
- Estrutura de menu interativo no console

---

## ⚙ Funcionalidades

O sistema permite:

- ✅ Criar contas para clientes
- ✅ Efetuar depósitos
- ✅ Efetuar saques
- ✅ Efetuar transferências entre contas
- ✅ Listar todas as contas cadastradas
- ✅ Visualizar saldo e limite de cada conta

---

## 🛠 Tecnologias Utilizadas

- **Java SE**
- **ArrayList** para armazenar contas
- **Scanner** para entrada de dados
- **SimpleDateFormat** e **Date** para manipulação de datas
- **NumberFormat** para formatação monetária
- Estrutura de classes com **Cliente**, **Conta**, **Banco** e **Utils**

---

## 📂 Estrutura do Projeto

- **Cliente.java** → Representa os clientes do banco
- **Conta.java** → Representa as contas bancárias, com saldo, limite e métodos de movimentação
- **Banco.java** → Classe principal, contém o menu interativo e gerencia as operações
- **Utils.java** → Classe utilitária para formatação de datas, valores e pequenas funções auxiliares

---

## 🚀 Como Executar

1. Clone este repositório:
```bash
  git clone https://github.com/gameplaybiel/Curso_Java.git
```

2. Abra a pasta do projeto no seu IDE (IntelliJ, Eclipse ou VS Code com extensão Java).
3. Navegue até a Seção 26 para encontrar o projeto bancário.
4. Execute a classe principal Banco.java.
5. Use o menu interativo no console para criar contas, depositar, sacar ou transferir valores.

---
## 🔍 Exemplo de Uso

```
    ====================================
    ============= ATM ==================
    ========= Bank =====================
    ====================================
    1- Criar conta
    2- Efetuar saque
    3- Efetuar depósito
    4- Efetuar transferência
    5- Listar contas
    6- Sair do sistema
```

---
## 💡 Observações

- O projeto foi desenvolvido reaproveitando código de um projeto anterior, com adaptações e melhorias para este contexto.
- Isso demonstra capacidade de reutilizar código funcional e adaptá-lo a novas necessidades, uma prática comum e eficiente no desenvolvimento profissional.
- Todos os métodos foram implementados de forma a garantir segurança básica, como evitar saques e transferências acima do saldo total.