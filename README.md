# blogPessoal-api
API (backend) para blog pessoal. Frontend separado (Angular).

## Descrição
API REST desenvolvida com Spring Boot (Java 17). Expondo endpoints para posts, temas e usuários; autenticação via Spring Security. Swagger disponível em /swagger-ui.html.

## Pré-requisitos
- JDK 17
- Maven
- MySQL ou outro banco configurado

## Setup rápido (DEV)
1. Copiar `.env.example` para `.env` e ajustar valores (especialmente SPRING_DATASOURCE_PASSWORD).
2. Importar o projeto no IntelliJ como "Maven project" e selecionar JDK 17.
3. Rodar com perfil dev: adicionar VM options `-Dspring.profiles.active=dev` ou criar `.env` com `SPRING_PROFILES_ACTIVE=dev`.
4. Com MySQL rodando, executar:
   - `mvn clean package`
   - `mvn spring-boot:run`

## Setup rápido (PROD)
Defina a variável de ambiente `JDBC_DATASOURCE_URL` com a URL JDBC completa (prod profile é ativado por padrão se não sobrescrito). Exemplo: `export JDBC_DATASOURCE_URL=jdbc:postgresql://host:5432/db?user=u&password=p`.

## Observações
- `src/main/resources/application-dev.properties` contém placeholders; adicione `spring.datasource.password` antes de rodar em DEV.
- Endpoints de API e documentação Swagger em `/swagger-ui.html`.

Se quiser, posso commitar `.env.example` e este README atualizado ou abrir um PR com as mudanças.