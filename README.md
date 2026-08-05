# blogPessoal-api
API para blog pessoal, consumo em Angular.

## Setup e execução (IntelliJ / Maven)

Requisitos:
- JDK 17
- Maven

Passos mínimos:
1. Importe o projeto como "Maven" no IntelliJ (File > Open, selecione pom.xml).
2. Copie `.env.example` para `.env` na raiz do projeto e ajuste credenciais locais.
3. Para perfil dev:
   - Defina `SPRING_PROFILES_ACTIVE=dev` (variável de ambiente) e garanta `SPRING_DATASOURCE_PASSWORD` está definido.
   - Exemplo (Linux/macOS): `export SPRING_PROFILES_ACTIVE=dev` e `export SPRING_DATASOURCE_PASSWORD=yourpass`.
4. Para perfil prod:
   - Defina `JDBC_DATASOURCE_URL` com a URL JDBC completa (ex.: `jdbc:postgresql://host:5432/db?user=u&password=p`).
   - `application-prod.properties` já usa `spring.datasource.url=${JDBC_DATASOURCE_URL}`.

Comandos (maven):
- Empacotar sem testes: `mvn -DskipTests package`
- Rodar com perfil dev via CLI: `SPRING_PROFILES_ACTIVE=dev SPRING_DATASOURCE_URL=jdbc:mysql://... SPRING_DATASOURCE_USERNAME=root SPRING_DATASOURCE_PASSWORD=pass mvn spring-boot:run`
- Ou crie uma Run Configuration no IntelliJ que passe as variáveis de ambiente.

Observações:
- Se o IntelliJ usar um runtime diferente e houver problemas, aponte a Run Configuration para a JDK 17 do sistema (Project Structure > SDKs / Project SDK).

> Nota: este repositório tem `src/main/resources/application-dev.properties` com `spring.datasource.url`, `spring.datasource.username` e `spring.datasource.password`. Ajuste `SPRING_DATASOURCE_PASSWORD` conforme indicado acima.
