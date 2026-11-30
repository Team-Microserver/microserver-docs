# DataSource·MyBatis 공통 프로젝트 구성

Framework Starter를 의존하는 Runtime에서 **Framework DB와 Business DB를 각각 연결하고, 각 매퍼가 담당 DB에서 SQL을 실행하도록** 구성한다. 작업 기준은 [프로젝트 생성과 개발 환경 구성](multi_project_setup.md)을 마친 `workspace`다. 기존 `workspace/microserver`의 구현을 참고해 새 프로젝트에 파일을 복사하고 아래 순서로 변경한다.

## 1. 의존성 추가

**목적** — 공통 모듈에 DB 연결과 SQL 실행 기능을 추가하고, Runtime에서 사용할 JDBC 드라이버를 선택한다.

파일 경로는 `workspace` 기준이다. 기존 `dependencies` 블록이 있으면 예제에서 필요한 선언을 그 안에 추가한다.

### 1.1 DataSource 모듈 — JDBC와 Lombok

`workspace/microserver-framework/microserver-framework-datasource/build.gradle`

```groovy
dependencies {
    // Spring JDBC, 트랜잭션 API, HikariCP를 제공한다.
    api 'org.springframework.boot:spring-boot-starter-jdbc'

    // 설정 속성 클래스의 @Getter와 @Setter를 컴파일할 때 처리한다.
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor platform("org.springframework.boot:spring-boot-dependencies:${rootProject.springBootVersion}")
    annotationProcessor 'org.projectlombok:lombok'
}
```

!!! tip "Lombok 버전 관리"
    Gradle의 `annotationProcessor`는 별도의 의존성 구성이므로, 여기도 Framework 루트와 같은 Spring Boot BOM을 적용한다.

### 1.2 MyBatis 모듈 — 세션과 매퍼 API

`workspace/microserver-framework/microserver-framework-mybatis/build.gradle`

```groovy
dependencies {
    // 두 DB의 세션을 구성하는 데 사용하는 기존 DataSource 모듈 의존성이다.
    implementation project(':microserver-framework-datasource')

    // Runtime에서도 @MapperScan과 @Param을 사용할 수 있도록 공개한다.
    api 'org.mybatis.spring.boot:mybatis-spring-boot-starter:4.1.0'
}
```

### 1.3 Runtime — 로컬 H2 드라이버

`workspace/microserver-runtime/build.gradle`

기존 `dependencies` 블록에 아래 한 줄을 추가한다.

```groovy
// local 프로파일이 사용하는 H2 JDBC 드라이버를 실행 클래스패스에 추가한다.
runtimeOnly 'com.h2database:h2'
```

Starter의 두 공통 모듈 `api` 선언과 앞 가이드의 Spring Boot BOM·Java Toolchain 설정을 유지한다. [Gradle `api`와 `implementation`](../gradle/gradle_api_dependency.md) · [MyBatis Starter 릴리스](https://github.com/mybatis/spring-boot-starter/releases)

## 2. 외부 YAML 연결

**목적** — Runtime이 실행 환경에서 받은 프로파일과 리소스 경로로 DB 접속 정보와 매퍼 위치를 읽게 한다.

### 2.1 외부 DataSource YAML 준비

`workspace/microserver_resource/config/application-context/local/application-datasource.yml`

기존 파일을 열어 `microserver.datasource` 아래에 `framework`와 `business`가 있는지 확인한다. 두 블록이 있으면 기존 값을 유지한다. 아래는 파일이 없을 때 사용할 로컬 H2 예시다. 이미 다른 로컬 DB를 사용 중이면 해당 환경의 접속 정보를 사용한다.

```yaml
microserver:
  datasource:
    framework:
      driver-class-name: org.h2.Driver
      jdbc-url: 'jdbc:h2:mem:frameworkdb;DB_CLOSE_DELAY=-1'
      username: sa
      password: ''
      maximum-pool-size: 5
      minimum-idle: 1
    business:
      driver-class-name: org.h2.Driver
      jdbc-url: 'jdbc:h2:mem:businessdb;DB_CLOSE_DELAY=-1'
      username: sa
      password: ''
      maximum-pool-size: 10
      minimum-idle: 1
```

### 2.2 외부 MyBatis YAML 준비

`workspace/microserver_resource/config/application-context/local/application-mybatis.yml`

기존 파일이 아래와 같으면 그대로 사용한다. 파일이 없으면 생성하고, 기존 경로가 다르면 아래 값으로 맞춘다. 4절과 5절에서 XML을 이 경로에 맞춰 배치한다.

```yaml
microserver:
  mybatis:
    config-location: 'classpath:/mybatis/mybatis-config.xml'
    framework:
      mapper-locations: 'classpath*:mybatis/mapper/framework/**/*.xml'
    business:
      mapper-locations: 'classpath*:mybatis/mapper/business/**/*.xml'
```

### 2.3 Runtime에서 외부 YAML 두 개 가져오기

`workspace/microserver-runtime/src/main/resources/application.yml`

- 기존 `spring.config.import`에 아래 두 경로가 있는지 확인하고, 빠진 항목을 추가한다.
- `spring.autoconfigure.exclude`에 `MybatisAutoConfiguration`을 추가한다. 두 DB용 세션은 4절의 Java 설정에서 등록한다.
- `spring.sql.init.mode: never`를 유지한다. 테스트 데이터는 검증 단계에서 준비한다.

**수정 후 예시**는 아래와 같다. 기존 애플리케이션 이름과 다른 설정은 유지하고, 아래 항목을 기존 `spring:` 블록에 합친다.

```yaml
spring:
  application:
    name: microserver-runtime
  config:
    import:
      - 'file:${microserver.resource-dir}/config/application-context/${spring.profiles.active}/application-datasource.yml'
      - 'file:${microserver.resource-dir}/config/application-context/${spring.profiles.active}/application-mybatis.yml'
  autoconfigure:
    exclude:
      - org.mybatis.spring.boot.autoconfigure.MybatisAutoConfiguration
  sql:
    init:
      mode: never
```

### 2.4 완료 기준

- `workspace/microserver_resource/config/application-context/local/`에 외부 YAML 두 개가 있고, DataSource YAML에는 두 DB 접속 설정, MyBatis YAML에는 공통 설정 XML 경로와 DB별 매퍼 패턴이 있다.
- Runtime의 `application.yml`에 두 파일의 import 경로와 MyBatis 기본 자동 구성 제외 항목이 있다.
- 실행 설정에서 `spring.profiles.active=local`, `microserver.resource-dir`에는 `workspace/microserver_resource`의 절대 경로를 전달한다. 이 값으로 두 import가 위 `local/` 디렉터리를 가리킨다. [Gradle·VS Code 실행 설정 확인](multi_project_setup.md#82)

!!! tip "외부 YAML과 XML을 찾는 위치"
    `file:`은 실행 환경의 파일시스템에서 YAML을 읽는다. `classpath:`는 빌드된 Runtime 또는 Framework 라이브러리에서 공통 XML을 찾고, `classpath*:`는 와일드카드로 DB별 매퍼 XML을 검색한다. 이 절에서는 YAML 연결을 준비하고, 실제 로딩과 DB 연결은 6절에서 기동 로그로 확인한다.

    [DataSource 설정 항목](../01_datasource/datasource_framework_setup.md) · [MyBatis 설정 항목](../01_datasource/mybatis_mapper_setup.md)

## 3. DataSource와 트랜잭션 관리자 등록

**목적** — 두 DB에 독립적인 커넥션 풀을 만들고, 각 풀에 JDBC 트랜잭션 관리자를 연결한다.

### 3.1 기존 Java 파일 두 개 복사

아래 원본 폴더에서 `MicroServerDataSourceProperties.java`와 `MicroServerDataSourceConfig.java`를 목적지 폴더로 복사한다. 목적지 폴더가 없으면 생성한다. 두 파일의 `package` 선언은 유지한다.

**원본 폴더**

```text
workspace/microserver/src/main/java/io/github/microserverlab/microserver/framework/datasource/
```

**목적지 폴더**

```text
workspace/microserver-framework/microserver-framework-datasource/src/main/java/io/github/microserverlab/microserver/framework/datasource/
```

복사한 `MicroServerDataSourceProperties.java`에서 아래 구성을 확인하고 그대로 사용한다. 이 클래스가 2.1의 YAML 속성을 두 객체에 각각 바인딩한다.

```java
@Getter
@ConfigurationProperties(prefix = "microserver.datasource")
public class MicroServerDataSourceProperties {

    private final DataSourceProperty framework = new DataSourceProperty();
    private final DataSourceProperty business = new DataSourceProperty();

    @Getter
    @Setter
    public static class DataSourceProperty {
        private String driverClassName;
        private String jdbcUrl;
        private String username;
        private String password;
        private int maximumPoolSize = 10;
        private int minimumIdle = 1;
    }
}
```

### 3.2 Framework에서 두 풀과 트랜잭션 관리자 구성

3.1에서 복사한 `MicroServerDataSourceConfig.java`를 열고 아래 순서로 수정한다.

1. **설정 클래스 선언 교체** — 기존 `@Configuration`과 해당 import를 제거한다. 아래 예제의 `@AutoConfiguration(before = { ... })`과 관련 import를 적용한다.
2. **두 풀의 설정 확인** — `@EnableConfigurationProperties`를 유지한다. `frameworkDataSource`는 `properties.getFramework()`, `businessDataSource`는 `properties.getBusiness()`로 각 풀을 만든다.
3. **관리자를 담당 풀에 연결** — 두 트랜잭션 관리자 메서드에 각각 `@Qualifier("frameworkDataSource")`와 `@Qualifier("businessDataSource")`를 유지한다. Business DataSource와 Business 트랜잭션 관리자의 `@Primary`도 유지한다.
4. **저장 후 3.3절 진행** — `AutoConfiguration.imports`에 이 설정 클래스를 등록한다.

**수정 후 전체 예시**

```java
package io.github.microserverlab.microserver.framework.datasource;

import javax.sql.DataSource;

import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.autoconfigure.AutoConfiguration;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.boot.jdbc.autoconfigure.DataSourceAutoConfiguration;
import org.springframework.boot.jdbc.autoconfigure.DataSourceTransactionManagerAutoConfiguration;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Primary;
import org.springframework.jdbc.datasource.DataSourceTransactionManager;
import org.springframework.transaction.PlatformTransactionManager;

@AutoConfiguration(before = {
        DataSourceAutoConfiguration.class,
        DataSourceTransactionManagerAutoConfiguration.class
})
@EnableConfigurationProperties(MicroServerDataSourceProperties.class)
public class MicroServerDataSourceConfig {

    @Bean
    public DataSource frameworkDataSource(MicroServerDataSourceProperties properties) {
        return createDataSource("microserver-framework-pool", properties.getFramework());
    }

    @Bean
    @Primary
    public DataSource businessDataSource(MicroServerDataSourceProperties properties) {
        return createDataSource("microserver-business-pool", properties.getBusiness());
    }

    @Bean
    public PlatformTransactionManager frameworkTransactionManager(
            @Qualifier("frameworkDataSource") DataSource dataSource) {
        return new DataSourceTransactionManager(dataSource);
    }

    @Bean
    @Primary
    public PlatformTransactionManager businessTransactionManager(
            @Qualifier("businessDataSource") DataSource dataSource) {
        return new DataSourceTransactionManager(dataSource);
    }

    private DataSource createDataSource(
            String poolName, MicroServerDataSourceProperties.DataSourceProperty property) {
        HikariConfig config = new HikariConfig();
        config.setPoolName(poolName);
        config.setDriverClassName(property.getDriverClassName());
        config.setJdbcUrl(property.getJdbcUrl());
        config.setUsername(property.getUsername());
        config.setPassword(property.getPassword());
        config.setMaximumPoolSize(property.getMaximumPoolSize());
        config.setMinimumIdle(property.getMinimumIdle());
        return new HikariDataSource(config);
    }
}
```

!!! note "왜 @Configuration을 @AutoConfiguration으로 바꾸는가"
    - **`@Configuration`**은 Spring 설정 클래스를 선언한다. 기존 단일 프로젝트에서는 메인 클래스의 컴포넌트 스캔이 이 설정을 찾았다. `@Import`로 명시적으로 가져오는 방법도 있다.
    - **`@AutoConfiguration`**도 Spring 설정 클래스를 선언한다. 분리 후 Framework 설정은 Runtime의 기본 스캔 범위 밖에 있으므로, Spring Boot가 라이브러리의 `AutoConfiguration.imports`에서 이 설정을 찾아 적용하도록 등록한다.

    [Spring Boot 자동 구성 등록](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html)

!!! tip "before로 어떤 설정을 앞에 두는가"
    `before`는 이 클래스의 Bean 정의를 아래 두 Spring Boot 기본 구성보다 먼저 등록하도록 지정한다.

    - **`DataSourceAutoConfiguration`**은 조건이 맞고 기존 DataSource가 없을 때 기본 DataSource를 구성한다. 예를 들어 `frameworkDataSource`와 `businessDataSource`가 먼저 등록되어 있으면 기본 풀 생성을 건너뛴다.
    - **`DataSourceTransactionManagerAutoConfiguration`**은 사용할 DataSource가 정해져 있고 기존 트랜잭션 관리자가 없을 때 기본 JDBC 관리자를 구성한다. 이 가이드에서는 두 관리자가 먼저 등록되어 기본 관리자 생성을 건너뛴다.

    여기서 지정하는 것은 Bean 정의 등록 순서다. 실제 DB 연결 시점은 각 풀의 초기화 과정에서 결정된다.

### 3.3 Spring Boot 자동 구성 목록에 등록

**목적** — Starter를 의존하는 Runtime이 기동할 때 Framework의 `MicroServerDataSourceConfig`를 찾도록 등록한다. 이 설정이 적용되면 Spring Boot는 2절에서 연결한 YAML 값을 사용해 3.2절의 **DataSource 두 개와 JDBC 트랜잭션 관리자 두 개**를 구성한다.

1. **폴더 만들기** — DataSource 모듈의 `src/main/resources` 아래에 `META-INF/spring` 폴더를 만든다.

    ```text
    workspace/microserver-framework/microserver-framework-datasource/
    └── src/main/resources/
        └── META-INF/spring/
    ```

2. **등록 파일 만들기** — 위 `spring` 폴더 안에 아래 이름으로 파일을 만든다. 파일이 이미 있으면 열어서 기존 항목을 유지한다.

    ```text
    org.springframework.boot.autoconfigure.AutoConfiguration.imports
    ```

3. **설정 클래스 등록하기** — 파일에 패키지를 포함한 클래스 이름을 한 줄로 추가하고 저장한다.

    ```text
    io.github.microserverlab.microserver.framework.datasource.MicroServerDataSourceConfig
    ```

!!! tip "파일명은 Spring Boot가 목록을 찾는 규약"
    Spring Boot는 클래스패스에서 아래 경로를 그대로 찾는다.

    ```text
    META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
    ```

    - **파일명** — `org.springframework.boot.autoconfigure.AutoConfiguration.imports` 전체가 파일 하나의 이름이다. 앞부분은 `@AutoConfiguration` 애너테이션의 전체 이름이고, `.imports`는 후보 목록에 사용하는 접미사다. 폴더는 `META-INF/spring/`까지이며, 파일명 안의 점은 그대로 둔다.
    - **파일 내용** — 위에서 추가한 `MicroServerDataSourceConfig`의 전체 클래스 이름은 Spring Boot가 불러올 자동 구성 후보를 가리킨다.
    - **VS Code에서 확인** — 탐색기에서 파일명이 `…`로 줄어 보이면 파일에 마우스를 올려 전체 이름을 확인한다.

!!! note "Spring Boot 자동 구성 목록이란"
    `AutoConfiguration.imports`는 **라이브러리가 제공하는 자동 구성 클래스의 후보 목록**이다. 파일에는 클래스의 전체 이름을 한 줄에 하나씩 적는다.

    1. Framework를 빌드하면 이 목록이 DataSource 모듈의 JAR에 포함된다. 로컬 개발에서 모듈의 빌드 결과를 직접 사용할 때도 리소스가 클래스패스에 포함된다.
    2. Runtime이 Starter를 의존하면 DataSource 모듈이 실행 클래스패스에 들어온다. Runtime 기동 시 Spring Boot는 클래스패스에서 정해진 경로의 목록을 읽고, 제외 설정이나 적용 조건을 확인해 사용할 설정을 결정한다.
    3. 이 클래스가 적용되면 클래스 안의 `@Bean` 메서드가 Bean 정의로 등록된다. 그래서 Runtime의 컴포넌트 스캔 범위 밖에 있는 Framework 설정도 적용된다.

    [Spring Boot 자동 구성 등록](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html)

!!! tip "META-INF는 어떤 폴더인가"
    `META-INF`는 JAR에 메타데이터를 넣는 표준 디렉터리다. 예를 들어 `META-INF/MANIFEST.MF`에는 JAR의 매니페스트를 두고, Spring Boot는 `META-INF/spring/` 아래의 정해진 파일 이름으로 자동 구성 목록을 찾는다.

    Gradle은 `src/main/resources` 아래의 상대 경로를 유지해 리소스를 복사한다. 그래서 소스에서 `src/main/resources/META-INF/spring/`에 두면, 빌드 후 클래스패스 루트와 JAR 내부에서 `META-INF/spring/`으로 찾을 수 있다.

### 3.4 완료 기준

- [ ] **파일 3개** — DataSource 모듈에 `MicroServerDataSourceProperties.java`, `MicroServerDataSourceConfig.java`, `AutoConfiguration.imports`가 있다.
- [ ] **자동 구성 등록** — `AutoConfiguration.imports`에 `MicroServerDataSourceConfig`의 전체 클래스 이름이 있다.
- [ ] **DB별 연결** — `frameworkTransactionManager`는 `@Qualifier("frameworkDataSource")`, `businessTransactionManager`는 `@Qualifier("businessDataSource")`를 사용한다.
- [ ] **모듈 빌드** — Framework 루트에서 아래 명령을 실행해 `BUILD SUCCESSFUL`을 확인한다.

```bash
./gradlew :microserver-framework-datasource:classes
```

Windows PowerShell

```powershell
.\gradlew.bat :microserver-framework-datasource:classes
```

4~5절을 적용한 뒤 [6절의 기동·조회 확인](#6)을 진행한다.

!!! note "서비스에서 트랜잭션 관리자를 선택하는 시점"
    3절에서는 두 관리자를 Bean으로 등록하는 작업까지 한다. 서비스 코드에 `@Transactional`을 붙이는 시점은 4절의 Framework 서비스 또는 5절의 Business 서비스를 연결할 때다.

    - **Framework DB를 조회하는 서비스 메서드**에는 `@Transactional(transactionManager = "frameworkTransactionManager", readOnly = true)`를 사용한다.
    - **Business DB를 조회하는 서비스 메서드**에는 `@Transactional(transactionManager = "businessTransactionManager", readOnly = true)`를 사용한다. Business 관리자는 `@Primary`이지만, 예제에서는 담당 DB가 코드에서 보이도록 이름을 적는다.

    매퍼가 접근할 DB는 `@MapperScan`으로 연결한 세션이 결정한다. 서비스에서는 그 세션과 같은 DataSource를 사용하는 관리자를 지정한다. [DataSource Bean 구현](../01_datasource/datasource_bean_setup.md)

## 4. MyBatis 세션과 Framework 매퍼 구성

**목적** — 3절에서 만든 두 DataSource에 각각 MyBatis 실행 경로를 연결한다. DB별로 `SqlSessionFactory`가 담당 SQL XML을 읽고, `SqlSessionTemplate`이 그 Factory를 사용해 매퍼 호출을 처리한다. 이 절에서는 Framework 매퍼를 Framework DB에 연결하고, 5절의 Runtime 업무 매퍼가 사용할 Business 세션도 준비한다.

### 4.1 설정 클래스와 매퍼 파일 복사

`workspace/microserver/src/main/`에서 아래 파일을 찾아 `workspace/microserver-framework/microserver-framework-mybatis/src/main/`에 **같은 상대 경로**로 복사한다. 목적지 폴더가 없으면 만든다. Java 파일의 `package` 선언은 유지한다.

| `src/main/` 아래 상대 경로 | 복사하는 이유 |
| --- | --- |
| `java/io/github/microserverlab/microserver/framework/mybatis/MicroServerMyBatisConfig.java` | 두 DB용 Factory와 Template을 만드는 기존 구성을 재사용한다. |
| `java/io/github/microserverlab/microserver/framework/mybatis/mapper/FrameworkLabelMapper.java` | Framework DB에 조회를 요청할 매퍼 인터페이스를 둔다. |
| `resources/mybatis/mybatis-config.xml` | 두 Factory가 함께 읽는 공통 MyBatis 설정을 제공한다. |
| `resources/mybatis/mapper/framework/FrameworkLabelMapper.xml` | Framework 매퍼가 실행할 SQL을 제공한다. |

### 4.2 설정 클래스 수정 및 세션 연결 확인

복사한 `MicroServerMyBatisConfig.java`를 열고 다음 순서로 수정한다.

1. **설정 클래스 선언 교체** — 기존 `@Configuration(proxyBeanMethods = false)`와 해당 import를 제거한다. 아래 import 두 개를 추가하고 기존 `@MapperScan` 위에 `@AutoConfiguration`을 적용한다.

    ```java
    import io.github.microserverlab.microserver.framework.datasource.MicroServerDataSourceConfig;
    import org.springframework.boot.autoconfigure.AutoConfiguration;
    ```

    **클래스 선언부의 수정 후 예시**

    ```java
    @AutoConfiguration(after = MicroServerDataSourceConfig.class)
    @MapperScan(
        basePackages = "io.github.microserverlab.microserver.framework.mybatis.mapper",
        sqlSessionTemplateRef = "frameworkSqlSessionTemplate")
    public class MicroServerMyBatisConfig {
        // 복사한 클래스의 기존 Bean 메서드와 createFactory 메서드를 그대로 둔다.
    }
    ```

2. **DB별 Bean 연결 확인** — 아래 순서로 연결되어 있는지 Factory와 Template 메서드의 `@Qualifier`를 확인한다.

    | DB | Factory에 주입하는 DataSource | Template에 주입하는 Factory | 매퍼가 사용하는 Template |
    | --- | --- | --- | --- |
    | Framework | `frameworkDataSource` | `frameworkSqlSessionFactory` | `frameworkSqlSessionTemplate` |
    | Business | `businessDataSource` | `businessSqlSessionFactory` | `businessSqlSessionTemplate` |

3. **XML 경로 연결 확인** — 두 Factory 메서드는 `microserver.mybatis.config-location`을 공유한다. Framework Factory는 `microserver.mybatis.framework.mapper-locations`, Business Factory는 `microserver.mybatis.business.mapper-locations`를 읽는지 확인한다.
4. **XML 로딩 코드 유지** — `createFactory`에 있는 XML 존재 검사, `SpringBootVFS`, `setConfigLocation`, `setMapperLocations` 호출을 그대로 둔다. Framework XML의 `namespace`는 `FrameworkLabelMapper`의 전체 클래스 이름, `select`의 `id`는 `findDisplayName`인지 확인한다.

!!! note "DataSource 구성 다음에 MyBatis 구성을 처리하는 이유"
    `after = MicroServerDataSourceConfig.class`는 DataSource 자동 구성의 Bean 정의를 먼저 처리하도록 지정한다. MyBatis Factory는 `@Qualifier`로 자기 DB의 DataSource Bean을 주입받는다. `@MapperScan`의 `sqlSessionTemplateRef`는 매퍼가 사용할 Template을 정한다.

    [기존 MyBatis 세션·매퍼·서비스 구현](../01_datasource/mybatis_session_mapper_setup.md)

### 4.3 MyBatis 자동 구성 목록에 등록

MyBatis 모듈의 아래 경로에 파일을 만든다. 파일이 이미 있으면 기존 항목을 유지하고 클래스 이름을 한 줄 추가한다.

**파일 경로**

```text
workspace/microserver-framework/microserver-framework-mybatis/src/main/resources/
└── META-INF/spring/
    └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

**파일에 넣을 내용**

```text
io.github.microserverlab.microserver.framework.mybatis.MicroServerMyBatisConfig
```

!!! tip "Framework 서비스까지 연결하는 경우"
    6.4절의 통합 테스트에서 `FrameworkLabelService`를 사용하려면 기존 Java 파일을 4.1과 같은 방식으로 MyBatis 모듈의 `framework/mybatis/service/` 패키지 경로에 복사한다. `MicroServerMyBatisConfig`에 `@Import(FrameworkLabelService.class)`를 추가하고 `org.springframework.context.annotation.Import`와 서비스 클래스를 import한다. 서비스의 조회 메서드가 지정한 `frameworkTransactionManager`를 유지한다.

### 4.4 완료 기준

- [ ] **Framework 파일 배치** — 설정 클래스와 매퍼 인터페이스, 공통 XML과 Framework SQL XML이 MyBatis 모듈에 있다.
- [ ] **두 세션 연결** — 두 Factory가 각각 담당 DataSource와 XML 패턴을 사용하고, Framework 매퍼 스캔은 `frameworkSqlSessionTemplate`을 참조한다.
- [ ] **자동 구성 등록** — MyBatis 모듈의 `AutoConfiguration.imports`에 `MicroServerMyBatisConfig`의 전체 이름이 있다.
- [ ] **모듈 빌드** — Framework 루트에서 아래 명령을 실행해 `BUILD SUCCESSFUL`을 확인한다.

```bash
./gradlew :microserver-framework-mybatis:classes
```

Windows PowerShell

```powershell
.\gradlew.bat :microserver-framework-mybatis:classes
```

이어서 5절에서 Business 매퍼와 SQL XML을 배치한다. 기존 Factory는 DB별 매퍼 XML을 찾지 못하면 기동에 실패하므로, Runtime 기동과 조회는 5절까지 적용한 뒤 [6절](#6)에서 확인한다.

## 5. Runtime 업무 매퍼와 SQL 배치

**목적** — 업무 조회 규칙과 SQL을 Runtime에서 관리하고, 4절에서 만든 Business 세션을 통해 **Business DB에서 실행**한다. 업무마다 달라지는 조회는 Runtime에서 수정할 수 있고, 커넥션 풀과 MyBatis 세션은 Framework가 공통으로 제공한다.

```text
BusinessLabelService → BusinessLabelMapper → businessSqlSessionTemplate
    → businessSqlSessionFactory → businessDataSource → Business DB
```

### 5.1 업무 파일 4개 복사

Java 파일은 아래 원본 폴더에서 Runtime 목적지 폴더로 복사한다. `mapper/`와 `service/` 하위 폴더 구조를 유지한다.

**Java 원본 폴더**

```text
workspace/microserver/src/main/java/io/github/microserverlab/microserver/business/mybatis/
```

**Java 목적지 폴더와 파일**

```text
workspace/microserver-runtime/src/main/java/io/github/microserverlab/microserver/runtime/business/mybatis/
├── BusinessMapperConfig.java
├── mapper/BusinessLabelMapper.java
└── service/BusinessLabelService.java
```

**SQL XML 복사**

1. **원본** — 기존 `microserver`에서 `BusinesskLabelMapper.xml`을 찾는다.

    ```text
    workspace/microserver/
    └── src/main/resources/mybatis/mapper/business/
        └── BusinesskLabelMapper.xml
    ```

2. **목적지** — Runtime의 아래 폴더에 복사하고, 복사본을 `BusinessLabelMapper.xml`로 저장한다.

    ```text
    workspace/microserver-runtime/
    └── src/main/resources/mybatis/mapper/business/
        └── BusinessLabelMapper.xml
    ```

### 5.2 Java 패키지를 바꾸고 Business 세션에 연결

1. **`mapper/BusinessLabelMapper.java`** — 아래 패키지로 변경한다. 기존 `findDisplayName` 메서드와 `@Param("code")`를 유지한다.

    ```java
    package io.github.microserverlab.microserver.runtime.business.mybatis.mapper;
    ```

2. **`BusinessMapperConfig.java`** — 파일의 패키지를 `io.github.microserverlab.microserver.runtime.business.mybatis`로 바꾸고, 기존 `@Configuration`을 유지한다. `@MapperScan`을 아래와 같이 변경해 업무 매퍼를 Business 세션에 연결한다.

    ```java
    @MapperScan(
        basePackages = "io.github.microserverlab.microserver.runtime.business.mybatis.mapper",
        sqlSessionTemplateRef = "businessSqlSessionTemplate")
    ```

3. **`service/BusinessLabelService.java`** — 패키지와 매퍼 import를 아래처럼 바꾼다. 기존 `@Service`와 조회 메서드의 `@Transactional(transactionManager = "businessTransactionManager", readOnly = true)`를 유지한다.

    ```java
    package io.github.microserverlab.microserver.runtime.business.mybatis.service;

    import io.github.microserverlab.microserver.runtime.business.mybatis.mapper.BusinessLabelMapper;
    ```

!!! note "업무 설정과 트랜잭션 관리자"
    `BusinessMapperConfig`는 Runtime 메인 클래스의 기본 컴포넌트 스캔 범위 안에 있어 `@Configuration`으로 발견된다. `@MapperScan`은 매퍼를 등록하면서 Business Template을 지정한다. 서비스의 `@Transactional`은 같은 `businessDataSource`를 사용하는 관리자를 지정한다.

### 5.3 SQL XML을 새 매퍼 이름에 연결

Runtime에 복사한 `src/main/resources/mybatis/mapper/business/BusinessLabelMapper.xml`을 열고 `<mapper>`의 `namespace`를 아래처럼 바꾼다. 기존 SQL과 `id="findDisplayName"`은 유지한다.

```xml
<mapper namespace="io.github.microserverlab.microserver.runtime.business.mybatis.mapper.BusinessLabelMapper">
```

!!! tip "매퍼와 SQL을 연결하는 두 가지 설정"
    - `@MapperScan`은 **Java 인터페이스**를 찾아 사용할 Template을 연결한다.
    - 외부 MyBatis YAML의 Business `mapper-locations`는 **SQL XML**을 찾아 Business Factory에 등록한다. XML의 `namespace`와 `id`를 맞춰야 `BusinessLabelMapper.findDisplayName()`에서 해당 SQL을 찾는다.

    [MyBatis-Spring 매퍼 등록](https://mybatis.org/spring/mappers.html)

### 5.4 완료 기준

- [ ] **파일 배치** — Runtime에 업무 Java 파일 3개와 `BusinessLabelMapper.xml`이 있다.
- [ ] **Java 연결** — `@MapperScan`이 Runtime의 업무 매퍼 패키지를 검색하고 `businessSqlSessionTemplate`을 사용한다. 서비스는 `businessTransactionManager`를 지정한다.
- [ ] **SQL 연결** — XML의 `namespace`가 업무 매퍼의 전체 클래스 이름과 일치하고, `select`의 `id`가 `findDisplayName`이다.

이어서 [6절](#6)에서 Runtime을 기동하고, 통합 테스트에서 업무 매퍼의 조회 결과가 `Business DB`인지 확인한다.

## 6. 빌드와 기동 확인

**목적** — Runtime이 로컬 Framework 구현과 리소스를 가져오고, 두 DB 연결과 SQL 등록이 정상적으로 초기화되는지 확인한다.

### 6.1 Gradle 빌드와 로컬 의존성 확인

1. **Framework 빌드** — `workspace/microserver-framework`에서 실행한다. 마지막에 `BUILD SUCCESSFUL`이 표시되는지 확인한다.

    ```bash
    ./gradlew build
    ```

    Windows PowerShell에서는 `.\gradlew.bat build`를 실행한다.

2. **Runtime 의존성 확인** — `workspace/microserver-runtime`으로 이동해 아래 명령을 실행한다. 출력에서 Starter가 로컬 Framework의 Starter 프로젝트로 치환됐는지 확인한다.

    ```bash
    ./gradlew dependencyInsight --dependency microserver-framework-starter --configuration runtimeClasspath
    ```

    Windows PowerShell에서는 `./gradlew` 대신 `.\gradlew.bat`를 사용한다. 로컬 프로젝트로 치환되지 않으면 Runtime 루트의 `gradle.properties`에 `useLocalFramework=true`가 있는지 확인한다.

### 6.2 Gradle로 Runtime 실행

1. **Runtime 루트에서 실행** — `workspace/microserver-runtime`에서 아래 명령으로 `local` 프로파일과 외부 리소스 경로를 전달한다.

    **macOS**

    ```bash
    resource_dir="$(cd ../microserver_resource && pwd)"
    ./gradlew bootRun --args="--spring.profiles.active=local --microserver.resource-dir=\"$resource_dir\""
    ```

    **Windows PowerShell**

    ```powershell
    $resourceDir = (Resolve-Path ..\microserver_resource).Path -replace '\\', '/'
    $runtimeArgs = '--spring.profiles.active=local --microserver.resource-dir="' + $resourceDir + '"'
    .\gradlew.bat bootRun --args=$runtimeArgs
    ```

2. **같은 터미널에서 확인** — 이번 실행 로그에서 `local` 활성화, Framework·Business 두 풀의 시작 완료, Runtime의 기동 완료를 확인한다. 비교할 로그는 [기동 완료 기준](#631)에 있다.
3. **종료** — 명령을 실행한 터미널에서 `Ctrl+C`를 누르고 프롬프트가 돌아오면 6.3절을 진행한다.

### 6.3 VS Code에서 Runtime 실행

**목적** — Gradle 기동 확인을 마친 뒤 VS Code의 실행 구성으로도 `local` 프로파일과 두 DB 커넥션 풀이 정상적으로 초기화되는지 확인한다.

1. **Gradle 실행 종료** — 6.2절의 `bootRun`이 실행 중이면 해당 터미널에서 `Ctrl+C`를 누른다. 프롬프트가 돌아오면 다음 단계로 이동한다.
2. **워크스페이스 열기** — MicroServer VS Code에서 `microserver-framework`와 `microserver-runtime`이 들어 있는 상위 `workspace` 폴더를 연다.
3. **Runtime 실행** — 왼쪽 **Run and Debug**를 열고, 상단 실행 구성 목록에서 **Microserver Runtime (local)** 을 선택한다. 초록색 실행 버튼을 누르거나 `F5`를 누른다.
4. **새 기동 로그 확인** — 하단 **Terminal** 패널에서 방금 시작한 Runtime의 로그를 연다. 아래 표에서 `local` 활성화, Framework·Business 풀 각각의 시작 완료, Runtime 기동 완료를 모두 확인한다. 두 풀의 로그가 나오는 순서는 달라질 수 있다.
5. **VS Code 실행 종료** — 확인이 끝나면 디버그 도구 모음의 **Stop** 버튼을 누른다.

#### 6.3.1 기동 완료 기준

| 로그에서 찾을 메시지 | 확인되는 내용 |
| --- | --- |
| `The following 1 profile is active: "local"` | `local` 프로파일 활성화 |
| `microserver-framework-pool - Start completed.` | Framework DB 커넥션 풀 초기화 |
| `microserver-business-pool - Start completed.` | Business DB 커넥션 풀 초기화 |
| `Started MicroserverRuntimeApplication` | Runtime 기동 완료 |

!!! tip "Java: Reload Projects가 필요한 경우"
    Gradle 의존성은 앞 단계에서 `build.gradle`에 이미 선언되어 있다. VS Code에 새 의존성이 반영되어 Java import 오류가 없다면 바로 실행하면 된다.

    Gradle 빌드는 성공했는데 VS Code에서 `@Param` 같은 import 오류가 남아 있다면 명령 팔레트에서 **Java: Reload Projects**를 실행한다. 이 명령은 기존 Gradle 설정을 다시 읽어 VS Code가 사용하는 Java 클래스패스를 갱신한다.

!!! note "실행 설정과 로그 위치"
    `workspace/.vscode/launch.json`의 **Microserver Runtime (local)** 구성은 `vmArgs`로 `local` 프로파일과 외부 리소스 경로를 전달한다. `"console": "integratedTerminal"` 설정으로 기동 로그가 하단 Terminal에 표시된다. [VS Code 실행 구성](multi_project_setup.md#72-launchjson)

### 6.4 통합 테스트로 매퍼 조회 확인

**목적** — 같은 키 `sample`을 두 DB에서 조회해 Framework 매퍼와 Business 매퍼가 각각 담당 DB에서 SQL을 실행하는지 확인한다. 두 Factory가 담당 매퍼의 SQL만 등록했는지도 함께 검사한다.

#### 테스트 준비와 코드 수정

1. **테스트 데이터 복사** — `workspace/microserver/src/test/resources/sql/`에서 아래 두 파일을 `workspace/microserver-runtime/src/test/resources/sql/`로 복사한다. 각 파일은 담당 H2 DB에 `mapper_label` 테이블을 만들고, 같은 키에 서로 다른 값을 넣는다.

    | 파일 | 담당 DB | `sample`의 값 |
    | --- | --- | --- |
    | `framework-mapper-fixture.sql` | Framework | `Framework DB` |
    | `business-mapper-fixture.sql` | Business | `Business DB` |

2. **Framework 서비스 복사 및 등록** — 이 테스트는 업무 서비스와 Framework 서비스를 각각 호출해 두 DB를 검증한다. Framework 쪽에서는 테스트의 `@Autowired FrameworkLabelService` 필드에 Spring이 서비스 Bean을 넣어 준다. 테스트가 서비스의 `findDisplayName("sample")`을 호출하면, 서비스는 `frameworkTransactionManager`가 관리하는 트랜잭션에서 `FrameworkLabelMapper`로 SQL을 실행한다.

    **① 기존 프로젝트의 서비스 파일을 Framework 모듈에 복사한다.** 원본은 기존 `microserver`에 있고, 새 Runtime은 Starter를 통해 Framework 모듈의 클래스를 사용한다. 아래 목적지 폴더가 없으면 만든 뒤 파일을 복사한다.

    **원본 파일**

    ```text
    workspace/microserver/src/main/java/io/github/microserverlab/microserver/framework/mybatis/service/FrameworkLabelService.java
    ```

    **복사할 목적지 파일**

    ```text
    workspace/microserver-framework/microserver-framework-mybatis/src/main/java/io/github/microserverlab/microserver/framework/mybatis/service/FrameworkLabelService.java
    ```

    파일을 담는 모듈이 바뀌어도 `src/main/java/` 아래 패키지 경로는 같으므로, 파일 첫 줄의 `package io.github.microserverlab.microserver.framework.mybatis.service;`는 유지한다. 테스트의 Framework 서비스 import도 이 패키지를 사용한다.

    **복사한 서비스의 최종 코드**

    ```java
    package io.github.microserverlab.microserver.framework.mybatis.service;

    import io.github.microserverlab.microserver.framework.mybatis.mapper.FrameworkLabelMapper;
    import org.springframework.stereotype.Service;
    import org.springframework.transaction.annotation.Transactional;

    @Service
    public class FrameworkLabelService {

        private final FrameworkLabelMapper mapper;

        public FrameworkLabelService(FrameworkLabelMapper mapper) {
            this.mapper = mapper;
        }

        @Transactional(transactionManager = "frameworkTransactionManager", readOnly = true)
        public String findDisplayName(String code) {
            return mapper.findDisplayName(code);
        }

        public String findLabel(String code) {
            return this.findDisplayName(code);
        }
    }
    ```

    **② 복사한 서비스를 Spring Bean으로 등록한다.** `FrameworkLabelService`에 `@Service`가 붙어 있어도, Runtime의 기본 스캔은 `io.github.microserverlab.microserver.runtime` 아래에서 시작한다. 복사한 서비스는 별도의 `framework.mybatis.service` 패키지에 있으므로, 4.3절에서 등록한 MyBatis 자동 구성에 `@Import`를 추가해 Spring이 이 서비스 객체를 생성하도록 한다. 이렇게 등록된 객체를 테스트의 `@Autowired`가 주입받는다.

    **수정할 설정 파일**

    ```text
    workspace/microserver-framework/microserver-framework-mybatis/src/main/java/io/github/microserverlab/microserver/framework/mybatis/MicroServerMyBatisConfig.java
    ```

    위 파일의 import 목록에 아래 두 줄을 추가한다.

    ```java
    import io.github.microserverlab.microserver.framework.mybatis.service.FrameworkLabelService;
    import org.springframework.context.annotation.Import;
    ```

    클래스의 기존 `@AutoConfiguration` 아래에 다음 줄을 추가하고 `@MapperScan`과 기존 Bean 메서드는 유지한다.

    ```java
    @Import(FrameworkLabelService.class)
    ```

    !!! tip "Spring @Import로 서비스와 설정 가져오기"
        **서비스 하나 등록** — 이 가이드의 `@Import(FrameworkLabelService.class)`는 MyBatis 자동 구성이 적용될 때 Framework 서비스를 Bean으로 등록한다. Runtime의 기본 스캔 범위 밖에 있는 서비스도 이렇게 등록하면 테스트의 `@Autowired` 필드에 주입된다.

        **여러 클래스 등록** — 클래스 목록을 중괄호로 감싼다. 아래는 두 번째 서비스가 있는 경우의 문법 예시다.

        ```java
        @Import({FrameworkLabelService.class, AnotherFrameworkService.class})
        ```

        **`@Configuration` 가져오기** — 별도 설정 클래스의 이름을 `@Import`에 지정한다. 예를 들어 `LabelConfiguration`에 서비스 Bean을 정의해 두면, `@Import(LabelConfiguration.class)`를 붙인 설정이 적용될 때 Spring이 `LabelConfiguration`을 읽고 그 안의 `@Bean` 정의도 등록한다.

        ```java
        @Configuration(proxyBeanMethods = false)
        class LabelConfiguration {
            @Bean
            FrameworkLabelService frameworkLabelService(FrameworkLabelMapper mapper) {
                return new FrameworkLabelService(mapper);
            }
        }

        @Configuration(proxyBeanMethods = false)
        @Import(LabelConfiguration.class)
        class ExampleConfiguration {
        }
        ```

        위 두 예시는 사용법을 보여준다. 실제 가이드에서는 `@Import(FrameworkLabelService.class)` 한 줄을 적용한다. VS Code의 미사용 import 경고는 애너테이션에서 가져온 타입을 참조하면 사라지며, Bean 주입은 테스트 실행으로 확인한다.

3. **통합 테스트 복사 및 패키지 수정** — 기존 `microserver/src/test/java` 아래 `io.github.microserverlab.microserver.mybatis`의 `MyBatisMapperIntegrationTest.java`를 Runtime의 아래 폴더에 복사한다.

    ```text
    workspace/microserver-runtime/src/test/java/
    └── io/github/microserverlab/microserver/runtime/mybatis/
        └── MyBatisMapperIntegrationTest.java
    ```

    테스트의 `package`를 새 폴더에 맞추고, Business 매퍼와 서비스의 두 `import`를 5절에서 실제로 배치한 `io.github.microserverlab.microserver.runtime.business.mybatis` 하위 패키지로 바꾼다. Framework 매퍼와 서비스의 `import`는 기존 Framework 패키지를 유지한다.

**Runtime 통합 테스트 최종 코드**

```java
package io.github.microserverlab.microserver.runtime.mybatis;

import static org.assertj.core.api.Assertions.assertThat;

import java.sql.Connection;
import java.sql.SQLException;
import javax.sql.DataSource;

import io.github.microserverlab.microserver.framework.mybatis.mapper.FrameworkLabelMapper;
import io.github.microserverlab.microserver.framework.mybatis.service.FrameworkLabelService;
import io.github.microserverlab.microserver.runtime.business.mybatis.mapper.BusinessLabelMapper;
import io.github.microserverlab.microserver.runtime.business.mybatis.service.BusinessLabelService;
import org.apache.ibatis.session.SqlSessionFactory;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.core.io.ClassPathResource;
import org.springframework.jdbc.datasource.init.ResourceDatabasePopulator;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.NONE)
class MyBatisMapperIntegrationTest {

    @Autowired
    FrameworkLabelService frameworkService;

    @Autowired
    BusinessLabelService businessService;

    @Autowired
    @Qualifier("frameworkDataSource")
    DataSource frameworkDataSource;

    @Autowired
    @Qualifier("businessDataSource")
    DataSource businessDataSource;

    @Autowired
    @Qualifier("frameworkSqlSessionFactory")
    SqlSessionFactory frameworkFactory;

    @Autowired
    @Qualifier("businessSqlSessionFactory")
    SqlSessionFactory businessFactory;

    @Test
    void queriesEachDatabaseThroughItsServiceAndMapper() throws SQLException {
        assertDatabaseUrl(frameworkDataSource, "jdbc:h2:mem:frameworkdb");
        assertDatabaseUrl(businessDataSource, "jdbc:h2:mem:businessdb");
        loadFixture(frameworkDataSource, "sql/framework-mapper-fixture.sql");
        loadFixture(businessDataSource, "sql/business-mapper-fixture.sql");

        assertThat(frameworkService.findDisplayName("sample")).isEqualTo("Framework DB");
        assertThat(businessService.findDisplayName("sample")).isEqualTo("Business DB");
        assertThat(businessService.findDisplayName("missing")).isNull();
    }

    @Test
    void registersOnlyTheStatementsOwnedByEachFactory() {
        String frameworkStatement = FrameworkLabelMapper.class.getName() + ".findDisplayName";
        String businessStatement = BusinessLabelMapper.class.getName() + ".findDisplayName";

        assertThat(frameworkFactory.getConfiguration().hasStatement(frameworkStatement)).isTrue();
        assertThat(frameworkFactory.getConfiguration().hasStatement(businessStatement)).isFalse();
        assertThat(businessFactory.getConfiguration().hasStatement(businessStatement)).isTrue();
        assertThat(businessFactory.getConfiguration().hasStatement(frameworkStatement)).isFalse();
    }

    private void assertDatabaseUrl(DataSource dataSource, String expected) throws SQLException {
        try (Connection connection = dataSource.getConnection()) {
            assertThat(connection.getMetaData().getURL()).isEqualTo(expected);
        }
    }

    private void loadFixture(DataSource dataSource, String path) {
        new ResourceDatabasePopulator(new ClassPathResource(path)).execute(dataSource);
    }
}
```

#### VS Code에서 실행하고 결과 확인

1. **테스트 설정 확인** — MicroServer VS Code에서 `workspace`를 열고 `workspace/.vscode/settings.json`의 `java.test.config`에 `microserver-runtime-local`이 있는지 확인한다. 이 항목의 `vmArgs`가 `local` 프로파일과 외부 리소스 경로를 전달한다.
2. **Runtime 테스트 설정 선택** — `java.test.defaultConfig`가 다른 구성을 가리키면 이번 실행에 사용할 이름을 아래처럼 지정한다. 기존 `java.test.config` 항목들은 유지한다. [VS Code 테스트 설정](multi_project_setup.md#73)

    ```json
    "java.test.defaultConfig": "microserver-runtime-local"
    ```

3. **테스트 실행** — Runtime의 `MyBatisMapperIntegrationTest.java`를 열고 클래스 위의 **Run Tests**를 누른다. 테스트가 자체 Spring 컨텍스트를 띄우므로 6.3절의 Runtime 실행은 종료한 상태에서 진행해도 된다.
4. **결과 확인** — 왼쪽 **Testing** 패널에서 테스트 클래스를 펼치고 아래 두 메서드가 모두 통과했는지 확인한다. 실패하면 해당 테스트를 선택해 **Peek Output**에서 예외 메시지와 기대값을 확인한다.

| 테스트 메서드 | 기대 결과 |
| --- | --- |
| `queriesEachDatabaseThroughItsServiceAndMapper` | 각 JDBC URL이 담당 H2 DB를 가리키고, `sample` 조회 결과가 각각 `Framework DB`와 `Business DB`다. Business DB의 `missing` 조회는 `null`이다. |
| `registersOnlyTheStatementsOwnedByEachFactory` | 두 Factory 모두 담당 매퍼의 SQL만 등록한다. |

!!! tip "Testing 패널에 Runtime 테스트가 보이지 않을 때"
    파일을 복사한 뒤에도 **Testing → microserver-runtime** 아래가 비어 있으면 VS Code가 새 테스트 소스 폴더를 아직 반영하지 않았을 수 있다. 실제로 Gradle에서는 테스트가 통과했지만, VS Code가 `src/test/java`와 `src/test/resources`를 프로젝트에 반영하기 전에는 목록에 나타나지 않았다.

    1. 명령 팔레트(macOS `⌘⇧P`, Windows `Ctrl+Shift+P`)에서 **Java: Reload Projects**를 실행하고 프로젝트 가져오기가 끝날 때까지 기다린다.
    2. **Testing** 패널에서 **microserver-runtime → io.github.microserverlab.microserver.runtime.mybatis → MyBatisMapperIntegrationTest**가 나타나는지 확인한다. 목록이 갱신되지 않으면 패널 상단의 **새로 고침(↻)** 을 누른다.
    3. Runtime 쪽 테스트 클래스 행의 **▶**를 누른다. 구성 선택창이 뜨면 **microserver-runtime-local**을 고르고, 두 테스트 메서드에 초록 체크가 표시되는지 확인한다.

    기존 `microserver`에도 같은 이름의 테스트가 있다. 실행 대상은 Testing 패널에서 누른 테스트 행으로 정해지고, 구성 선택창은 그 실행에 전달할 옵션을 정한다.

!!! tip "기동 확인과 통합 테스트의 차이"
    6.3절의 기동 로그는 두 커넥션 풀이 초기화됐음을 보여준다. 이 절의 테스트는 웹 서버 없이 Spring 컨텍스트를 띄우고, 두 로컬 H2 인메모리 DB에 fixture를 실행해 실제 SQL 결과를 검증한다. 코드의 JDBC URL 기대값과 SQL은 2.1절의 로컬 H2 예시를 기준으로 한다.

    [기존 통합 테스트와 fixture 예제](../01_datasource/mybatis_integration_verification.md)

| 증상 | 확인할 위치 |
| --- | --- |
| `driver-class-name`의 드라이버를 찾을 수 없음 | 외부 YAML의 드라이버 이름과 Runtime의 `runtimeOnly` 의존성 |
| `MyBatis 설정 XML을 찾을 수 없습니다` | MyBatis 모듈의 `src/main/resources/mybatis/mybatis-config.xml`과 외부 YAML의 `config-location` |
| `매퍼 XML을 찾을 수 없습니다` | Framework·Runtime 각각의 `src/main/resources` 경로와 외부 YAML의 DB별 `mapper-locations` |
| `Invalid bound statement` | XML의 `namespace`·`id`, 매퍼의 Template, 해당 Factory의 XML 검색 패턴 |
| `mapper_label` 테이블이 없음 | 테스트 fixture를 담당 DataSource에 실행했는지 확인. `spring.sql.init.mode: never`에서는 기동 시 테스트 테이블을 만들지 않는다. |

## 7. 구성 완료와 다음 단계

### 7.1 완료 기준

아래 항목을 모두 확인하면 **DataSource·MyBatis 공통 프로젝트 구성**을 완료한 것이다.

- [ ] **공통 구성 등록** — Framework Starter를 사용하는 Runtime에서 두 DataSource, JDBC 트랜잭션 관리자, MyBatis 세션이 자동 구성된다.
- [ ] **두 경로로 기동 확인** — Gradle과 VS Code에서 Runtime을 각각 `local`로 실행하고, 두 Hikari 풀의 `Start completed`와 Runtime의 `Started` 로그를 확인했다.
- [ ] **업무 SQL 연결 확인** — Runtime의 업무 매퍼와 SQL XML을 배치하고 Business 세션에 연결했다.
- [ ] **매퍼 통합 테스트 통과** — Runtime의 `MyBatisMapperIntegrationTest`에서 같은 키가 두 DB의 서로 다른 값을 반환하고, 각 Factory에 담당 SQL만 등록되는지 확인했다.

### 7.2 다음 단계 — 통합 테스트와 패키징·실행 검증

1. **Gradle 테스트 실행 정리** — 터미널에서도 `local` 프로파일과 외부 리소스 경로를 전달해 Runtime 통합 테스트를 재현한다.
2. **Runtime 실행 JAR 생성** — `bootJar`로 패키징하고, Framework 라이브러리와 실행에 필요한 MyBatis 리소스가 포함됐는지 확인한다.
3. **패키징된 JAR 실행** — 외부 리소스 경로를 지정해 `java -jar`로 실행하고, `local` 활성화와 두 DB 풀의 기동을 확인한다.
