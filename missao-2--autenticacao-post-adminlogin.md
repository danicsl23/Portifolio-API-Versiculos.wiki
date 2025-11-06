## Missão 2 – Autenticação de administrador (POST /admin/login)

Teste o login com credenciais válidas, inválidas e campos em branco.  
Observe mensagens de erro, tempo de resposta e se há proteção contra tentativas repetidas e automatizadas de login.

| Cód. | Descrição                                                       | Resultado Esperado                                               | Resultado Obtido                                                | Conclusão                                                  |
|------|------------------------------------------------------------------|------------------------------------------------------------------|------------------------------------------------------------------|-------------------------------------------------------------|
| 1    | Teste o login com credenciais válidas                           | Acesso autorizado com status code 200                            | Acesso autorizado com status code 200                            | O comportamento do sistema está de acordo com o esperado.   |
| 2    | Teste o login com credenciais inválidas                         | Login não autorizado com status code 401 – mensagem de erro      | Login não autorizado com status code 401 – mensagem de erro      | Sistema está funcionando conforme esperado.                 |
| 3    | Teste o login com campos em branco                              | Login não autorizado com status code 401 – mensagem de erro      | Login não autorizado com status code 401 – mensagem de erro      | Sistema está funcionando conforme esperado.                 |
| 4    | Login em branco e senha correta                                 | Login não autorizado com status code 401 – mensagem de erro      | Login não autorizado com status code 401 – mensagem de erro      | Sistema está funcionando conforme esperado.                 |
| 5    | Login correto e senha em branco                                 | Login não autorizado com status code 401 – mensagem de erro      | Login não autorizado com status code 401 – mensagem de erro      | Sistema está funcionando conforme esperado.                 |
| 6    | Senha correta e login errado                                    | Login não autorizado com status code 401 – mensagem de erro      | Login não autorizado com status code 401 – mensagem de erro      | Sistema está funcionando conforme esperado.                 |
| 7    | Método PUT ao invés de POST                                     | A página não deve ser acessada via método PUT                    | A página não é acessada via método PUT                           | Sistema está funcionando conforme esperado.                 |

