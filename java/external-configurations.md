---
Título: "Configuración externa en aplicaciones Java: cómo administrar cambios en producción"
Autor: "Héctor Fabio Lame"
Fecha: "Noviembre, 2026"
Palabras clave: ["Java", "Spring Boot", "Quarkus", "Kubernetes", "Configuración"]
---

# Configuración externa en aplicaciones Java: cómo administrar cambios en producción

- **Autor:** Héctor Fabio Lame
- **Fecha:** Noviembre, 2026
- **Resumen:** recomendaciones prácticas para administrar la configuración de aplicaciones Java basadas en Spring Boot o Quarkus y qué esperar cuando un valor cambia en producción.
- **Licencia:** [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

---

## 1. Introducción

Cambiar una dirección IP, un puerto de base de datos, un tiempo de espera o una credencial de seguridad parece sencillo hasta que te das cuenta que son varias las aplicaciones que dependen de ese mismo valor y el cambio afecta todo producción. ¿Dónde se debe administrar? ¿Quién puede validar el cambio y aprobarlo? ¿La aplicación lo debe recibir al iniciar, al reiniciarse o mientras continúa atendiendo solicitudes en caliente? ¿Cómo se verifica y cómo se revierte?

Externalizar la configuración permite que una misma aplicación se ejecute en distintos entornos sin incluir todos sus valores dentro del artefacto. Pero centralizarla o gestionarla en GIT, Kubernetes o un servicio Cloud no resuelve todas las preguntas.

La estrategia de cambio también debe incluir el alcance del mismo, el mecanismo de entrega, la seguridad y el comportamiento esperado de la aplicación durante una actualización.

Este artículo recorre esas decisiones con ejemplos de código para Spring Boot y Quarkus, usando Java 25.

## 2. Objetivo

Al leer este artículo podrá tener una comprensión y visión general de cómo:

- Diferenciar configuración, secretos, descubrimiento y enrutamiento de servicios.
- Mapear propiedades y validarlas en Spring Boot y Quarkus.
- Entender el alcance que da Spring Cloud Config mediante GIT.
- Usar ConfigMaps y Secrets de manera correcta.
- Elegir una estrategia según el tamaño, el entorno y la necesidad de la externalización.
- Definir controles básicos para cambios manuales o automatizables en producción.

## 3. Conceptos clave

### Un valor de Configuración no es lo mismo que un secreto

La configuración incluye parámetros que cambian entre entornos o que conviene ajustar sin reconstruir el artefacto: una URL, un límite de concurrencia, un tiempo de espera o el nombre de un tema de mensajería. Un secreto es un valor confidencial, como una contraseña, una clave privada o un token. 

No basta con ocultar el valor en un archivo de propiedades, también es importante controlar quién puede leerlo, cómo se distribuye, cuánto tiempo vive y cómo se actualiza.

### La Configuración no implica descubrimiento de servicios

Un nombre DNS o una URL pueden aparecer como valores de configuración, pero resolver a qué instancia enviar cada solicitud es otra responsabilidad. Kubernetes Service, un Balanceador de carga, un Gateway o una Malla de servicios pueden encargarse del descubrimiento y el enrutamiento.

Si cambia un registro DNS, el efecto o la respuesta de un aplicativo puede depender del TTL, de las cachés del resolver y del runtime, o de las conexiones ya abiertas. Actualizar un archivo central no garantiza que la aplicación actualice de inmediato una conexión existente o resuelva otra vez el nombre. Para ese tipo de cambios se debe tener en cuenta el valor de registro del DNS, permisos de red, cachés, tiempos de conexión, reintentos y pools de conexiones.

### Etapas de una actualización

- Se registra el cambio en una fuente de verdad. 
- Un mecanismo de entrega lo hace disponible para efectuar cambio. 
- El framework enlaza ese valor con una propiedad tipada. 
- Finalmente, la aplicación debe poder usar el nuevo valor. 

Puede suceder que una configuración esté correctamente actualizada en GIT o Kubernetes Config y que la aplicación todavía no la haya adoptado, eso depende del mecanismo de entrega y actualización.

```mermaid
flowchart LR
    A[Solicitud del cambio] --> B[Revisión y Validación]
    B --> C[Registro o Versionamiento]
    C --> D[Entrega: inicio, reinicio]
    D --> E[Actualización]
    E --> F[Verificación]
    F -->|Falla| G[Reversión Controlada]
    G --> C
```

## 4. Implementación práctica

Los siguientes fragmentos de código son basados en:

- Java 25. 
- Spring Boot 4.1.x  
- Spring Cloud 2025.1.x;
- Quarkus LTS 3.40.x

### 4.1. Mapear propiedades de configuración

Es importante agrupar y determinar las propiedades de configuración, convertirlas a tipos útiles de Java y validar los valores al inicio de la aplicación. Esto evita propagar cadenas sin validar o errores en el despliegue.

#### Spring Boot

En el archivo `application.yaml` se pueden definir valores predeterminados y permitir que el entorno los reemplace:

```yaml
catalog:
  client:
    url: ${CATALOG_CLIENT_URL:https://catalog.computerx.test}
    timeout: ${CATALOG_CLIENT_TIMEOUT:2s}
```

En Java 25, un `record` puede representar la configuración de manera simple.

```java
package com.computerx.catalog;

import java.net.URI;
import java.time.Duration;

import jakarta.validation.constraints.NotNull;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;

@ConfigurationProperties("catalog.client")
@Validated
public record CatalogClientProperties(
        @NotNull URI url,
        @NotNull Duration timeout) {
}
```

Descubrimiento de la clase de propiedades en la aplicación:

```java
@SpringBootApplication
@ConfigurationPropertiesScan
public class CatalogApplication {
    public static void main(String[] args) {
        SpringApplication.run(CatalogApplication.class, args);
    }
}
```

En el archivo pom.xml icluye la dependecia de validación (`spring-boot-starter-validation`) y consume las clases de propiedades mediante inyección de dependencias:

```java
@Service
public class CatalogClient {
  private final CatalogClientProperties properties;

  public CatalogClient(CatalogClientProperties properties) {
    this.properties = properties;
  }

  public URI endpoint() {
    return properties.url();
  }
}
```

Spring Boot aplica jerarquía entre fuentes, con ello evita definir el mismo valor en varios lugares o generar errores de ambiguedad. Para este ejemplo, `CATALOG_CLIENT_URL` reemplaza el valor predeterminado.

#### Quarkus

Quarkus recomienda agrupar propiedades relacionadas con `@ConfigMapping`, sobre SmallRye Config. Con el mismo contrato lógico:

```java
package com.computerx.catalog;

import java.net.URI;
import java.time.Duration;

import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithDefault;

@ConfigMapping(prefix = "catalog.client")
public interface CatalogClientConfig {
    URI url();

    @WithDefault("2S")
    Duration timeout();
}
```

En `application.properties`:

```properties
catalog.client.url=${CATALOG_CLIENT_URL:https://catalog.computerx.test}
catalog.client.timeout=${CATALOG_CLIENT_TIMEOUT:2S}
```

La interfaz se inyecta en un bean CDI. Los nombres de variables de entorno poseen reglas de conversión que son propias del framework; Valida el nombre exacto para propiedades con guiones, índices o segmentos dinámicos.

```java
@ApplicationScoped
public class CatalogClient {
  private final CatalogClientConfig config;

  public CatalogClient(CatalogClientConfig config) {
    this.config = config;
  }

  public URI endpoint() {
    return config.url();
  }
}
```

Tanto en Quarkus como en Spring Boot existen propiedades de compilación y propiedades de ejecución. Cambiar una propiedad fija durante la compilación requiere re-construir la aplicación; las propiedades de ejecución pueden venir del entorno del despliegue.

### 4.2. Centralizar con GIT y Spring Cloud Config

Spring Cloud Config Server expone fuentes de propiedades respaldadas principalmente por GIT. El repositorio puede contener valores compartidos y específicos por aplicación y perfil:

```text
application.yml
catalog-api.yml
catalog-api-prod.yml
```

`application.yml` puede alojar valores compartidos que realmente sean comunes. `catalog-api-prod.yml` puede contener parámetros que no sean secretos específicos del servicio y del entorno. 

Es importante determinar qué archivos deben convertirse en el lugar donde todos escriben: una propiedad global puede ampliar el radio de impacto de un cambio.

Ejemplo de un servidor de configuraciones basado en Spring Boot 4.1.x:

```xml
<properties>
    <java.version>25</java.version>
    <spring-cloud.version>2025.1.3</spring-cloud.version>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Agrega `spring-cloud-config-server` y habilita el servidor:

```java
@SpringBootApplication
@EnableConfigServer
public class ConfigServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}
```

Configura el acceso externo al repositorio:

```yaml
server:
  port: 8888
spring:
  application:
    name: config-server
  cloud:
    config:
      server:
        git:
          uri: ${CONFIG_REPO_URI}
          default-label: main
          clone-on-start: true
```

Cada cliente debe agregar `spring-cloud-starter-config` y configurar el punto de entrada con Spring Boot Config Data:

```properties
spring.application.name=catalog-api
spring.config.import=optional:configserver:
spring.cloud.config.uri=${CONFIG_SERVER_URL:http://localhost:8888}
spring.cloud.config.label=${CONFIG_LABEL:main}
```

En producción, si faltan valores de configuración, es necesario hacer obligatoria la importación, definir reintentos, tiempos de espera y alta disponibilidad. 

GIT aporta historial, revisión, etiquetas y posibilidad de apuntar a una rama, etiqueta o un commit determinado. 

GIT no es un gestor de secretos por defecto. No se recomienda almacenar credenciales en texto plano en el repositorio. 

El cliente obtiene toda la configuración al arrancar; para propagar cambios en procesos existentes se necesita una estrategia adicional de refresco, mensajería o reinicio ante cambios. 

`@RefreshScope` y Spring Cloud Bus son algunas opciones que pueden configurarse para actualizaciones "en caliente".

### 4.3. Entregar valores mediante Kubernetes

Un archivo `ConfigMap` está pensando para almacenar datos no confidenciales y un archivo `Secret` para almacenar valores sensibles en Base64 pero no necesariamente cifrados.

Se recomienda Aplicar RBAC (Control de acceso basado en Roles) de mínimo privilegio e integrar un gestor externo de secretos.

El siguiente ejemplo ilustra la forma de consumir parámetros como variables de entorno. El objeto Secret debe aprovisionarse de forma segura.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: catalog-settings
data:
  CATALOG_CLIENT_URL: "http://catalog-api:8080"
  CATALOG_CLIENT_TIMEOUT: "2s"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  template:
    spec:
      containers:
        - name: web-app
          image: computerx/web-app:1.0.0
          envFrom:
            - configMapRef:
                name: catalog-settings
          env:
            - name: PAYMENT_API_KEY
              valueFrom:
                secretKeyRef:
                  name: payment-provider
                  key: api-key
```

Las variables de entorno se establecen cuando se crea el contenedor. Actualizar el ConfigMap o el Secret no cambia el entorno de un proceso que ya se está ejecutando; normalmente hay que recrear los Pods mediante un despliegue controlado.

Si se monta un ConfigMap o un Secret como volúmen, Kubernetes puede proyectar actualizaciones de forma eventual, pero la aplicación debe volver a leer el archivo para leer el nuevo valor.

Spring Boot puede importar árboles de configuración montados con `configtree:`. Quarkus ofrece la extensión opcional `quarkus-kubernetes-config`, que puede leer ConfigMaps y Secrets directamente de la API de Kubernetes. Esta opción requiere permisos RBAC para la cuenta de servicio de la aplicación. 

En muchos despliegues, mapear valores al Pod mediante el manifiesto evita otorgar a cada proceso acceso directo a la API.

Para habilitar esa integración en un proyecto Quarkus, se debe agregar el artefacto `io.quarkus:quarkus-kubernetes-config` al gestor de dependencias de Quarkus. 

Configura los nombres de ConfigMaps y Secrets por entorno, limita los permisos de la cuenta de servicio al espacio de nombres y valida que el arranque falle de forma clara si falta alguna fuente o valor de configuración obligatorio.

### 4.4. Recargar o reiniciar

Una actualización dinámica no es automáticamente mejor que un reinicio. Se debe asegurar que el framework y el componente que consume la propiedad pueden actualizarse de forma segura. 

Cambiar una URL puede requerir crear un cliente nuevo; cambiar una contraseña de conexión puede exigir renovar conexiones; cambiar una propiedad de compilación en Quarkus implica reconstrucción de la aplicación. 

Si no existe una forma validada de refresco, un despliegue gradual con reinicio puede ser más aconsejable.

En servicios que usan DNS es fundamental comprobar TTL y las cachés del runtime, pero también los pools de conexiones y los reintentos.

Un nombre puede resolver a la dirección nueva y, aun así, el proceso conservar sockets con la dirección anterior.

## 5. Elegir según el entorno

| Contexto | Punto de partida | Cuándo centralizar más |
| --- | --- | --- |
| Aplicación monolítica en una plataforma cloud | Configuración de la plataforma y gestor de secretos; artefacto inmutable | Cuando se requieren auditoría común, promoción entre entornos o cambios frecuentes sin desplegar código |
| Aplicación comercial web en una sola plataforma | Variables o archivos externos para valores no sensibles; secretos en el almacén administrado | Cuando hay varios equipos, entornos o requisitos de aprobación y trazabilidad |
| Microservicios en Kubernetes | ConfigMaps para parámetros, Secrets o almacén externo para secretos; cambios declarativos y despliegue controlado | Cuando se necesita gobernar muchos servicios, compartir parámetros estables o coordinar cambios entre equipos |
| Servicios Java distribuidos fuera de Kubernetes o en varios entornos | Mecanismo propio de la plataforma, variables y gestor de secretos | Spring Cloud Config con GIT puede convenir si el equipo necesita versionar y servir centralmente fuentes de propiedades para varios clientes Spring |

Servicios administrados como AWS AppConfig o Azure App Configuration pueden abarcar de forma satisfactoria la gestión centralizada.

Cada proveedor tiene sus mecanismos de acceso, publicación y refresco; evalúa su latencia, disponibilidad, identidad de carga de trabajo, precio y comportamiento si el servicio no responde. 

## 6. Buenas prácticas operativas

La configuración debe tener un ciclo de vida explícito, incluso cuando el equipo aún no tenga CI/CD. Automatizar el proceso ayuda a repetir controles; no reemplaza la definición de responsabilidades.

1. **Asigna responsables.** Infraestructura administra DNS, red, clúster y plataforma; desarrollo define las propiedades y su efecto funcional. Si hay SRE, valida riesgo operativo, observabilidad y reversión. Aclara la frontera por escrito.
2. **Clasifica cada propiedad.** Registra si es pública, sensible, de compilación o de ejecución; qué equipo la administra; cómo se entrega; y si requiere reinicio, redespliegue o refresco.
3. **Revisa y registra cambios.** Usa revisión por pares y un historial. En un proceso manual, conserva solicitud, aprobación, valor anterior, valor nuevo sin exponer secretos, responsable, hora y resultado.
4. **Valida antes de aplicar.** Comprueba formato, rango y dependencias. Valida también la configuración completa en un entorno previo cuando un valor afecta varias aplicaciones.
5. **Reduce el alcance compartido.** Comparte solo propiedades que deban ser comunes. Documenta la precedencia y evita que un valor global anule silenciosamente el valor específico de un servicio.
6. **Protege secretos por separado.** Usa identidad de carga de trabajo, privilegios mínimos, rotación y auditoría. En lo posible No publiques tokens o contraseñas en commits, registros, capturas o mensajes de error.
7. **Decide la adopción.** Especifica si el cambio lo toma un proceso nuevo, un reinicio gradual o un mecanismo de refresco probado. No prometas actualización en caliente sin verificar toda la cadena.
8. **Define verificación y reversión.** Observa salud, errores y latencia después del cambio. Conserva la última configuración conocida como válida y un procedimiento para restaurarla.
9. **Establece una excepción de emergencia.** Permite acelerar aprobaciones ante una incidencia, pero exige registrar quién actuó, qué cambió, por qué y cómo se revisará después.
10. **Automatiza progresivamente.** Empieza con una lista de verificación y revisión manual. Añade validación automática, promoción entre entornos, despliegue gradual y GITOps cuando el volumen o el riesgo lo justifique.

## 7. Conclusiones

No existe una fuente universal de configuración que sea la mejor para todas las aplicaciones.

GIT ofrece trazabilidad y revisión; Kubernetes integra la configuración con el ciclo de vida de los Pods; los servicios administrados reducen trabajo de operación; y las variables o archivos externos suelen bastar para una aplicación pequeña. 

La decisión correcta depende de quién administra el dato, cómo llega al proceso, cuánto tarda en aplicarse y qué impacto tendría en caso de fallo.

GIT es útil como fuente de información versionada y auditable. La actualización de un registro no implica la propagación del cambio.

Diseña y valida la estrategía de cambio: dónde queda declarado cada valor de configuración y cómo lo adopta cada instancia. 

## 8. Referencias

- [Spring Boot: Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Spring Boot: System Requirements](https://docs.spring.io/spring-boot/system-requirements.html)
- [Spring Cloud: Release Train Compatibility](https://spring.io/projects/spring-cloud#overview)
- [Spring Cloud Config: Client](https://docs.spring.io/spring-cloud-config/reference/client.html)
- [Kubernetes: ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Kubernetes: Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Quarkus: Configuration Reference](https://quarkus.io/guides/config-reference)
- [Quarkus: Kubernetes Config](https://quarkus.io/guides/kubernetes-config)
- [Quarkus: Release and support status](https://quarkus.io/releases/)

## 9. Créditos y licencia

Artículo basado en experiencias de laboratorio del autor y la documentación oficial enlazada en las referencias. El contenido se distribuye bajo la licencia [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
