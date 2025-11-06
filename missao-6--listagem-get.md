## Missão 6 – Listagem de versículos (GET)

Explore a listagem de versículos com diferentes volumes de dados.  
Verifique se a resposta é consistente, se há paginação (caso aplicável) e se o conteúdo está completo.

| Cód. | Ação                                               | O que o sistema deveria fazer                                      | O que o sistema está fazendo                                       | O que o sistema deveria fazer diferente?                                                       |
|------|----------------------------------------------------|--------------------------------------------------------------------|--------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| 1    | Executa a API sem informar um TOKEN                | Informar erro que o TOKEN não foi informado                        | 400 Requisição inválida – servidor não entendeu a requisição       | Mensagem deveria ser mais clara, indicando ausência do TOKEN                                  |
| 2    | Executa a API com TOKEN inválido                   | Informar erro que o TOKEN é inválido                               | 400 Requisição inválida – servidor não entendeu a requisição       | Mensagem deveria indicar claramente que o TOKEN é inválido                                     |
| 3    | Executa a API com TOKEN expirado                   | Informar erro que o TOKEN está expirado                            | 400 Requisição inválida – servidor não entendeu a requisição       | Mensagem deveria ser mais específica, indicando que o TOKEN expirou                            |
| 4    | Verificar se a listagem mostra os resultados corretos | Listar corretamente os versículos cadastrados                      | O sistema está listando os resultados corretamente                  | Nenhuma correção necessária – comportamento está conforme o esperado                           |
