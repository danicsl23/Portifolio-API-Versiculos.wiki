## Usuário (Sem Cadastro)

### 1. Obter Versículo Aleatório**
- **Como** usuário, **quero** clicar em um botão para obter um versículo aleatório da Bíblia, **para** que eu possa refletir ou compartilhar com outras pessoas.
- **Critérios de Aceitação**:
  - O endpoint `GET /api/versiculo` deve retornar um versículo aleatório.
  - O versículo deve incluir as informações: livro, capítulo, número do versículo e texto.
  - Deve haver opções para copiar o versículo, compartilhar em redes sociais e ouvir o versículo usando a API de voz do navegador.

---

## Administrador (Com Autenticação)

### 1. Login Seguro
- **Como** administrador, **quero** fazer login com segurança usando JWT, **para** gerenciar os versículos da API.
- **Critérios de Aceitação**:
  - O endpoint `POST /api/admin/login` deve autenticar o administrador com credenciais válidas.
  - Um token JWT deve ser gerado e retornado.
  - O token deve expirar após um período configurado (ex.: 1 hora).

### 2. Inserir Versículo
- **Como** administrador, **quero** adicionar novos versículos com informações detalhadas, **para** expandir o banco de dados de versículos.
- **Critérios de Aceitação**:
  - O endpoint `POST /api/admin/versiculo` deve permitir a inserção de versículos.
  - Os campos obrigatórios são: livro, capítulo, número do versículo e texto.
  - O versículo deve ser armazenado no banco de dados em memória.

### 3. Editar Versículo
- **Como** administrador, **quero** editar versículos existentes, **para** corrigir ou atualizar informações.
- **Critérios de Aceitação**:
  - O endpoint `PUT /api/admin/versiculo/{id}` deve permitir a edição de versículos.
  - Deve retornar um erro 404 se o versículo não for encontrado.
  - As alterações devem ser refletidas no banco de dados.

### 4. Excluir Versículo
- **Como** administrador, **quero** excluir versículos que não são mais relevantes, **para** manter o banco de dados organizado.
- **Critérios de Aceitação**:
  - O endpoint `DELETE /api/admin/versiculo/{id}` deve permitir a exclusão de versículos.
  - Deve retornar um erro 404 se o versículo não for encontrado.
  - O versículo deve ser removido do banco de dados.

### 5. Listar Versículos
- **Como** administrador, **quero** visualizar todos os versículos cadastrados, **para** gerenciar o banco de dados.
- **Critérios de Aceitação**:
  - O endpoint `GET /api/admin/versiculos` deve retornar uma lista de todos os versículos.
  - A lista deve incluir as informações: livro, capítulo, número do versículo e texto.
