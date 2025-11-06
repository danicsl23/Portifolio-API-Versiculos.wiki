## US 5 – Excluir versículo (DELETE)

| Condição de Teste                     | Resultado Esperado                                               | Camada |
|--------------------------------------|------------------------------------------------------------------|--------|
| 5.1 Enviar DELETE com ID válido      | Versículo é excluído com sucesso e retorna status 204            | API    |
| 5.2 Enviar DELETE com ID inexistente | Retorna erro 404 indicando que o versículo não existe            | API    |