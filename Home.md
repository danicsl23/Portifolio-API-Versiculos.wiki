# 📚 Documentação de Testes da API de Versículos

Bem-vindo à Wiki do projeto **PORTFOLIO-API-VERSICULOS**. Aqui você encontrará toda a documentação relacionada aos testes realizados na API, seguindo a norma **ISO-29119-3**.

---

## 🧩 Estrutura da Wiki

### 🔹 [Refinamento das User Stories](Refinamento-das-User-Stories)
Análise detalhada das funcionalidades, critérios de aceitação e regras de negócio da API.

### 🔹 [Plano e Estratégia de Testes](PlanoEstrategia)
Visão geral do épico, user stories e estimativas de esforço.

### 🔹 [Casos de Teste por Funcionalidade](Casos-de-Teste)
Testes organizados por User Story, com condições e resultados esperados:

- **Funcionalidades:**
### US 1 – [Obter um versículo aleatório (GET)](#us-1--obter-um-versiculo-aleatorio-get)
### US 2 – Fazer login (POST)
### US 3 – Inserir versículo (POST)
  - US 4 – Editar versículo (PUT)
  - US 5 – Excluir versículo (DELETE)
  - US 6 – Listar versículos (GET)

---

### 🔹 [Testes Exploratórios](Testes-Exploratorios)
Missões de teste usando heurísticas VADER, executadas via Postman:

- **Missões:**
  - Missão 1 – Aleatoriedade (GET /versiculo)
  - Missão 2 – Autenticação (POST /admin/login)
  - Missão 3 – Inserção (POST)
  - Missão 4 – Edição (PUT)
  - Missão 5 – Exclusão (DELETE)
  - Missão 6 – Listagem (GET)

---

### 🔹 [Testes Não-Funcionais](Testes/NaoFuncionais)
Testes de desempenho, segurança, usabilidade e confiabilidade.

### 🔹 [Testes Automatizados](Testes/Automatizados)
Cenários automatizados com resultados obtidos e conclusões.

### 🔹 [Mapeamento de Dados de Teste](Testes/Dados)
Credenciais, payloads e registros utilizados nos testes.

### 🔹 [Defeitos Conhecidos](Testes/Defeitos)
Lista de bugs identificados com descrição e camada afetada.

---

## 🛠️ Referências

- [ISO/IEC/IEEE 29119](https://www.iso.org/standard/45194.html)
- [Postman](https://www.postman.com/)
- [Swagger](https://swagger.io/)