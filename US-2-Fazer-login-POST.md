## 🔹 US 2 – Fazer login (POST)

| ID   | Condição de Teste                                              | Resultado Esperado                                               | Camada     |
|------|----------------------------------------------------------------|------------------------------------------------------------------|------------|
| 2.1  | Enviar POST com credenciais válidas                            | Retorna status 200 e token de autenticação                       | API        |
| 2.2  | Enviar POST com login correto e senha incorreta                | Retorna status 401 com mensagem de erro de autenticação          | API        |
| 2.3  | Enviar POST com campos em branco                               | Retorna status 400 com mensagem de erro de autenticação          | API        |
| 2.4  | Enviar POST com formato inválido (ex.: JSON malformado)        | Retorna status 400 com mensagem de erro de autenticação          | API        |
| 2.5  | Enviar POST com usuário inexistente                            | Retorna status 401 com mensagem de erro de autenticação          | API        |
| 2.6  | Verificar se o token gerado é válido e utilizável nos endpoints protegidos | Token permitido nos acessos aos endpoints protegidos | API        |
| 2.7  | Tentar login múltiplas vezes                                   | Retorna erro 401, e se houver proteção, bloqueia após X tentativas | Segurança |