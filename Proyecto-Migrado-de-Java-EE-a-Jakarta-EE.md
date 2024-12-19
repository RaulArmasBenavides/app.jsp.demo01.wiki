Proyecto Migrado de Java EE a Jakarta EE

Este proyecto fue originalmente desarrollado utilizando Java EE y ha sido migrado a Jakarta EE para aprovechar las funcionalidades modernas y la compatibilidad con las nuevas especificaciones de la plataforma. A continuación, se describen los detalles del proceso de migración y los cambios realizados:

Motivación de la Migración

La migración de Java EE a Jakarta EE se realizó con los siguientes objetivos principales:

Actualización Tecnológica: Jakarta EE es la evolución de Java EE, que incluye mejoras y soporte actualizado.

Compatibilidad con Servidores Modernos: Uso de servidores compatibles con Jakarta EE 10, como GlassFish 8, Payara 6 y WildFly 27.

Mantenimiento a Largo Plazo: Adoptar estándares modernos que faciliten la evolución del proyecto.

Cambios Principales

1. Actualización de Paquetes

Todas las referencias a javax.* se actualizaron a jakarta.*. Ejemplos:

javax.servlet ➔ jakarta.servlet

javax.persistence ➔ jakarta.persistence

2. Dependencias Actualizadas

Se incluyeron las nuevas dependencias de Jakarta EE:

Jakarta Servlet API: jakarta.servlet-api-5.0.0.jar

Jakarta EE Full Profile: jakarta.jakartaee-api-10.0.0.jar

Estas dependencias reemplazan a las antiguas librerías de Java EE.

3. Actualización de Configuraciones

Los archivos de configuración XML, como web.xml, fueron adaptados para usar los esquemas de Jakarta EE.

Antes:

xmlns="http://xmlns.jcp.org/xml/ns/javaee"

Después:

xmlns="https://jakarta.ee/xml/ns/jakartaee"

4. Compatibilidad con Servidores

El proyecto fue configurado para ejecutarse en servidores compatibles con Jakarta EE 10:

GlassFish 8

Payara 6

WildFly 27

Requisitos para Ejecutar el Proyecto

Entorno de Desarrollo

JDK 11 o superior.

Servidor compatible con Jakarta EE 10.

IDE actualizado (NetBeans, IntelliJ IDEA, Eclipse).

Configuración del Classpath

Agrega las dependencias de Jakarta EE al classpath si no usas un gestor de dependencias como Maven o Gradle.

Pasos para Desplegar

Compilar el Proyecto:

Utiliza tu IDE o herramientas de línea de comandos para limpiar y construir el proyecto.

Desplegar en el Servidor:

Copia el archivo WAR generado al directorio de despliegue del servidor (por ejemplo, glassfish/domains/domain1/autodeploy).

Probar en el Navegador:

Accede al proyecto en: http://localhost:8080/.

Beneficios de la Migración

Modernización: Uso de una plataforma activa y en evolución.

Compatibilidad: Acceso a características mejoradas y soporte extendido.

Rendimiento: Mejoras en el rendimiento y la escalabilidad.

Si tienes alguna pregunta o necesitas ayuda con el despliegue, no dudes en contactarme.