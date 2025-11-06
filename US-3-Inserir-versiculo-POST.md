## US 3 – Inserir versículo (POST)

| Condição de Teste                                         | Resultado Esperado                                               | Camada |
|-----------------------------------------------------------|------------------------------------------------------------------|--------|
| 3.1 Enviar requisição POST com versículo válido           | Versículo é criado com sucesso e retorna status 201              | API    |
| 3.2 Enviar requisição POST com campos obrigatórios faltando | Retorna erro 400 com mensagem de validação                    | API    |
| 3.3 Enviar versículo duplicado                            | Retorna erro 409 indicando conflito                              | API    |