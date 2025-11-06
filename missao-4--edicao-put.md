## Missão 4 – Edição de versículos (PUT)

Explore o endpoint de edição de versículos testando diferentes cenários com tokens inválidos, versículos inexistentes e formatos inesperados.  
Verifique se as alterações são persistidas corretamente e se as mensagens de erro são claras.

| Cód. | Descrição                                               | Resultado Esperado                                               | Resultado Obtido                                                  | Conclusão                                                                 |
|------|----------------------------------------------------------|------------------------------------------------------------------|-------------------------------------------------------------------|---------------------------------------------------------------------------|
| 1    | Executa a API sem informar um TOKEN                      | O sistema devolva erro informando que o TOKEN não foi informado | 400 Requisição inválida – sintaxe inválida                        | O sistema agiu corretamente, mas poderia melhorar a clareza da mensagem. |
| 2    | Executa a API com TOKEN inválido                         | O sistema devolva erro informando que o TOKEN é inválido         | 400 Requisição inválida – sintaxe inválida                        | O sistema agiu corretamente, mas poderia melhorar a clareza da mensagem. |
| 3    | Executa a API com TOKEN expirado                         | O sistema devolva erro informando que o TOKEN expirou            | 403 Token expirado                                                | O sistema agiu corretamente, mas poderia melhorar a clareza da mensagem. |
| 4    | Executa a API com versículo com erro                     | O sistema devolva erro “Versículo não encontrado”                | 400 Requisição inválida – sintaxe inválida                        | O sistema agiu corretamente, mas poderia melhorar a clareza da mensagem. |
| 5    | Editar versículo inexistente                             | O sistema devolva erro “Versículo não encontrado”                | “Versículo não encontrado”                                        | Comportamento está de acordo com a documentação funcional.               |
| 6    | Editar versículo com formato inesperado                  | O sistema devolva erro “Versículo não encontrado”                | “Versículo não encontrado”                                        | Comportamento está de acordo com a documentação funcional.               |
| 7    | Verificar se as alterações são persistidas corretamente  | Versículo alterado deve aparecer corretamente ao ser listado     | Versículos listados com as alterações realizadas                  | Comportamento está de acordo com a documentação funcional.               |
