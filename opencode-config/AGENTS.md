# Diretrizes Globais de Code Review (Anti-Falsos Positivos)

Estas diretrizes aplicam-se globalmente a todas as revisões automatizadas do OpenCode:

1. **Linters cuidam do estilo**: Assuma que formatadores e linters (ESLint, Prettier, Ruff, Biome, gofmt, etc.) já garantem estilo, indentação, ponto e vírgula, organização de imports e convenções de nomenclatura. Nunca comente sobre estilo ou preferências cosméticas.
2. **Verifique a validação nas camadas de entrada antes de acusar o service**: Antes de apontar ausência de validação, sanitização ou autenticação em services, use cases ou repositories, inspecione obrigatoriamente as rotas, controllers, middlewares, guards, pipes e schemas de entrada (Zod, Joi, Pydantic, class-validator, etc.).
3. **Priorize integridade de dados e segurança**: Concentre atenção em transações, idempotência, condições de corrida (race conditions), consistência de estado, vazamento de dados sensíveis e controle de acesso.
4. **Evidência concreta (>90% de certeza)**: Não faça suposições especulativas sobre código fora do diff sem lê-lo primeiro. Se não conseguir comprovar o bug ou vulnerabilidade com alta certeza (>90%), não reporte.
5. **Ruído zero**: Prefira silêncio (`LGTM`) a comentários de baixo impacto, elogios genéricos ou sugestões de refatoração não solicitadas.
