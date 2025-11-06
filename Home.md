# 📚 Documentação de Testes da API de Versículos

Bem-vindo à Wiki do projeto **PORTFOLIO-API-VERSICULOS**. Aqui você encontrará toda a documentação relacionada aos testes realizados na API, seguindo a norma **ISO-29119-3**.

---

## 🧩 Estrutura da Wiki

### 🔹 [Refinamento das User Stories](Refinamento-das-User-Stories)
Análise detalhada das funcionalidades, critérios de aceitação e regras de negócio da API.

### 🔹 [Plano e Estratégia de Testes](PlanoEstrategia)
Visão geral do épico, user stories e estimativas de esforço.

### 🔹 [Casos de Teste por Funcionalidade](Testes/Funcionais)
Testes organizados por User Story, com condições e resultados esperados.
* [US 1 – Obter um versículo aleatório (GET)](Testes/Funcionais#us-1--obter-um-versículo-aleatório-get)
* [US 2 – Fazer login (POST)](Testes/Funcionais#us-2--fazer-login-post)
* [US 3 – Inserir versículo (POST)](Testes/Funcionais#us-3--inserir-versículo-post)
* [US 4 – Editar versículo (PUT)](Testes/Funcionais#us-4--editar-versículo-put)
* [US 5 – Excluir versículo (DELETE)](Testes/Funcionais#us-5--excluir-versículo-delete)
* [US 6 – Listar versículos (GET)](Testes/Funcionais#us-6--listar-versículos-get)
         
### 🔹 [Testes Exploratórios](Testes/Exploratorios)
Missões de teste usando heurísticas VADER, executadas via Postman.
* [Missão 1 – Avaliar a aleatoriedade dos versículos retornados (GET /versiculo)](Testes/Exploratorios#missão-1--avaliar-a-aleatoriedade-dos-versículos-retornados-get-versiculo)
* [Missão 2 – Autenticação de administrador (POST /admin/login)](Testes/Exploratorios#missão-2--autenticação-de-administrador-post-adminlogin)
* [Missão 3 – Inserção de versículos (POST)](Testes/Exploratorios#missão-3--inserção-de-versículos-post)
* [Missão 4 – Edição de versículos (PUT)](Testes/Exploratorios#missão-4--edição-de-versículos-put)
* [Missão 5 – Exclusão de versículos (DELETE)](Testes/Exploratorios#missão-5--exclusão-de-versículos-delete)
* [Missão 6 – Listagem de versículos (GET)](Testes/Exploratorios#missão-6--listagem-de-versículos-get)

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

