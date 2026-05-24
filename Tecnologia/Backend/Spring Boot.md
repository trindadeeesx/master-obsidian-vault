---
titulo: "Spring Boot"
dominio: "Tecnologia"
tags:
  - tecnologia
  - backend
  - java
status: "🟢 Completo"
criado: "2024-03-10"
modificado: "2026-05-17"
---

# ⚙️ Spring Boot

## Visão Geral

Spring Boot é um framework open-source da Pivotal/VMware para criar aplicações Java standalone e production-ready com o mínimo de configuração. Construído sobre o ecossistema Spring Framework, ele resolve o problema histórico de verbosidade e complexidade de configuração do Spring tradicional. A filosofia central é **convention over configuration**: o framework toma decisões sensatas por padrão, permitindo que o desenvolvedor substitua apenas o que precisa customizar.

A **autoconfiguração** é o coração do Spring Boot: ao iniciar, o framework varre o classpath em busca de bibliotecas presentes e configura automaticamente os beans correspondentes. Se `spring-boot-starter-data-jpa` está presente e há um banco de dados configurado, o Spring Boot cria automaticamente o DataSource, o EntityManagerFactory e os repositórios JPA. Se `spring-boot-starter-security` está presente, configura segurança HTTP básica. Os **starters** são dependências Maven/Gradle que agrupam tudo necessário para uma funcionalidade: `spring-boot-starter-web` inclui Spring MVC, Jackson, Tomcat embutido e validação; `spring-boot-starter-test` inclui JUnit 5, Mockito e AssertJ.

O servidor embutido (Tomcat por padrão, substituível por Jetty ou Undertow) elimina a necessidade de deploy em servidor externo — a aplicação é um JAR executável com `java -jar`. As **anotações centrais** definem a estrutura: `@SpringBootApplication` é a combinação de `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`; `@RestController` define controllers REST; `@Service` marca a camada de negócio; `@Repository` marca a camada de persistência; `@Bean` define beans gerenciados pelo container. A **injeção de dependência** por construtor é a abordagem preferida por ser imutável, testável e explícita.

## Por Que Importa

O **Spring Actuator** expõe endpoints de observabilidade prontos para produção: `/actuator/health` (status da aplicação e dependências), `/actuator/metrics` (métricas integráveis com Prometheus), `/actuator/info` (metadados da aplicação). Os **Spring Profiles** (`@Profile("prod")`, `application-dev.properties`) permitem configuração diferente por ambiente sem modificar código. O Spring Boot 3 exige Java 17+ e traz suporte nativo a Virtual Threads do Java 21 (Project Loom — escalabilidade massiva para I/O-bound) e compilação nativa com GraalVM (binários menores, startup instantâneo — ideal para Lambda e containers efêmeros).

## Distinções Fundamentais

| Aspecto | Descrição |
|---------|-----------|
| Autoconfiguração | Detecta dependências no classpath e configura beans automaticamente sem XML |
| Starters | Grupos de dependências por funcionalidade; eliminam gerenciamento manual de versões |
| Injeção por construtor | Preferida sobre @Autowired em campo; imutável, testável, sem reflection em runtime |
| Virtual Threads (Java 21) | Thread leve gerenciada pela JVM; permite milhares de threads concorrentes sem overhead |

## Conexões

```
Spring Boot
├── relacionado com: [[JPA e Hibernate]]
├── fundamento de: [[Microserviços]]
└── pressupõe: [[Padrão Service]]
```

## Notas de Estudo

> "Spring Boot não remove a complexidade — ele a esconde atrás de convenções sensatas. Entender o que acontece por baixo transforma um usuário em um engenheiro."
> — Josh Long, *Spring Boot in Action*

## Links

← [[Index - Tecnologia]] | → [[Padrão Service]] | → [[JPA e Hibernate]]

---
*Backlinks automáticos*: JPA e Hibernate · Padrão Repository · JWT Authentication · Microserviços · Escravos de Maria - Backend
