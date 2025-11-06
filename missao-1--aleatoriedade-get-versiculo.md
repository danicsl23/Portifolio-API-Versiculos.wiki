## Missão 1 – Avaliar a aleatoriedade dos versículos retornados (GET /versiculos)

Explore o endpoint público de obtenção de versículos aleatórios.  
Teste o comportamento da API ao realizar múltiplas chamadas consecutivas.  
Observe se os versículos retornados são variados, completos e bem estruturados.  
Avalie também se há mensagens de erro claras e se o endpoint mantém sua estabilidade.

| Cód. | Descrição                                | Resultado Esperado                                                       | Resultado Obtido                                                       | Conclusão                                                                 |
|------|------------------------------------------|--------------------------------------------------------------------------|------------------------------------------------------------------------|---------------------------------------------------------------------------|
| 1    | Obtenção de versículos aleatórios        | Correto. A cada execução deve retornar um versículo diferente.           | Correto. A cada execução um versículo diferente foi retornado.         | A API está funcionando corretamente no que diz respeito à aleatoriedade. |
| 2    | Obtenção de versículos consecutivos      | Que todos os versículos sejam diferentes, completos e bem estruturados.  | Correto. Todos os versículos retornados foram diferentes e completos.  | A API está funcionando corretamente quanto à estrutura e variedade.      |
| 3    | Usar o verbo POST ao invés do GET        | Que a API devolva uma mensagem de erro indicando que o verbo não é suportado. | Correto. A API devolveu uma mensagem de erro clara e objetiva.         | A API está funcionando corretamente quanto à aceitação de verbos HTTP.   |