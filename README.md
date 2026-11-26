# ☕ Spring Boot API com CI — Sistemas Distribuídos

API REST em **Java 17 + Spring Boot 3.5** criada na disciplina de Sistemas Distribuídos, com testes automatizados e pipeline de **Integração Contínua no GitHub Actions**.

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.5-6DB33F?style=flat&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
[![CI](https://github.com/ItaloAlessandro/SD/actions/workflows/CI.yml/badge.svg)](https://github.com/ItaloAlessandro/SD/actions/workflows/CI.yml)

## ✨ O que tem aqui

- Endpoint REST com **Spring Web**
- Monitoramento de saúde da aplicação com **Spring Boot Actuator**
- Testes de unidade/integração com **JUnit 5 + Spring Boot Test**
- **Pipeline de CI**: a cada push ou pull request na `main`, o GitHub Actions compila o projeto e roda todos os testes

## 📡 Endpoints

| Método | Rota               | Descrição                     |
|--------|--------------------|-------------------------------|
| GET    | `/hello`           | Retorna `Hello, World!`       |
| GET    | `/actuator/health` | Status de saúde da aplicação  |

## 🚀 Como executar

Pré-requisito: **JDK 17+** (o Maven Wrapper já está incluso).

```bash
git clone https://github.com/ItaloAlessandro/SD.git
cd SD

./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run
```

Acesse `http://localhost:8080/hello`.

### Rodar os testes

```bash
./mvnw test
```

## 🔄 Integração Contínua

O workflow [`.github/workflows/CI.yml`](.github/workflows/CI.yml) executa:

1. Checkout do código
2. Configuração do JDK 17 (Temurin) com cache do Maven
3. Build com Maven — compilação + execução dos testes
