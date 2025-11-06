## US 4 – Editar versículo (PUT)

| Condição de Teste                                      | Resultado Esperado                                               | Camada |
|--------------------------------------------------------|------------------------------------------------------------------|--------|
| 4.1 Enviar PUT com ID válido e dados atualizados       | Versículo é atualizado com sucesso e retorna status 200          | API    |
| 4.2 Enviar PUT com ID inexistente                      | Retorna erro 404 com mensagem de versículo não encontrado        | API    |
| 4.3 Enviar PUT com dados inválidos                     | Retorna erro 400 com mensagem de validação                       | API    |