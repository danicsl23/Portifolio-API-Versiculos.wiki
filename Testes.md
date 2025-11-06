## 🔹 US 1 – Obter um versículo aleatório (GET)

| Condição de Teste | Resultado Esperado | Camada |
|-------------------|--------------------|--------|
| 1. Enviar requisição GET ao endpoint `/versiculo` | Retorna status 200 e um versículo aleatório em formato JSON | API |
| 2. Verificar se o versículo retornado muda entre chamadas | Versículos diferentes são retornados em chamadas consecutivas | API |
| 3. Verificar se o versículo retornado contém todos os campos esperados (ex.: texto, referência) | Todos os campos obrigatórios estão presentes e preenchidos | API |
| 4. Simular alta carga de requisições GET | API mantém tempo de resposta aceitável e não retorna erro | Desempenho |
| 5. Verificar se o endpoint está acessível sem autenticação | O retorno do versículo funciona, se for público | Segurança |