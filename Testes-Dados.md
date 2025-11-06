## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|------|------|-------------|--------|
| username: "Dani", senha: "2307" | Credenciais de login | Autenticação (A1) | Válido e funcional |
| Versículos com id: 3 | Registro de versículos | Exclusão (A7) | Não reconhecido pela API |
| Versículos com id: 1 e id: 2 | Registro de versículos | Exclusão (A7) | Excluídos corretamente |
| Versículo atualizado {texto: "Novo texto", livro: "João", capítulo: 3, versículo: 16} | Payload de edição | Atualização (A4) | Atualizado corretamente |
| Versículos aleatórios retornados por GET /api/versiculos | Registro de versículos | Listagem (A9) | Retorno e resumo visual dos versículos |
| Lista de versículos cadastrados | Array de registros | Listagem (A9) | Retorno com sucesso |
