# Soluciones: práctica de importación Maven en Eclipse

Entorno previsto: Windows, Eclipse 2020-03 y JDK Oracle 1.8.0_202.

Los mensajes de error son aproximados: pueden variar según la versión de Maven y el idioma.

**Después de cada cambio en el `pom.xml`:** clic derecho en el proyecto > **Maven > Update Project** (Alt+F5) y vuelve a lanzar **Run As > Maven install**.

## 1. ej1-funciona

- **Fallo esperado:** ninguno. Compila y pasa los 3 tests a la primera.
- **Solución:** no hay que tocar nada.

Si este proyecto falla, el problema está en el entorno y conviene resolverlo antes de seguir:

| Mensaje | Causa probable | Qué hacer |
|---|---|---|
| `No compiler is provided in this environment. Perhaps you are running on a JRE rather than a JDK?` | Eclipse usa un JRE en lugar del JDK | En **Window > Preferences > Java > Installed JREs**, añade y marca la carpeta del JDK 1.8.0_202 |
| `Could not transfer artifact ... from/to central` | Sin acceso a Maven Central (red, proxy o certificados) | Revisa la conexión y el `settings.xml` en **Preferences > Maven > User Settings** |

## 2. ej2-version-java

- **Fallo esperado:** el `pom.xml` pide Java 11 y el JDK 8 no sabe compilar para esa versión.
- **Mensaje aproximado en Maven install:**

```
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.8.1:compile
(default-compile) on project ej2-version-java: Fatal error compiling: invalid target release: 11
```

- **En Eclipse** también puede aparecer un aviso de que no hay ningún JRE compatible con `JavaSE-11`.
- **Solución:** en el `pom.xml`, cambia las dos propiedades de `11` a `1.8`:

```xml
<maven.compiler.source>1.8</maven.compiler.source>
<maven.compiler.target>1.8</maven.compiler.target>
```

El código no se toca, porque solo usa Java 8.

## 3. ej3-dependencia

- **Fallo esperado:** la versión 3.99.0 de `commons-lang3` no existe y Maven no puede descargarla.
- **Mensaje aproximado en Maven install:**

```
[ERROR] Failed to execute goal on project ej3-dependencia: Could not resolve dependencies for project
com.practica:ej3-dependencia:jar:1.0.0: Could not find artifact
org.apache.commons:commons-lang3:jar:3.99.0 in central (https://repo.maven.apache.org/maven2)
```

- **En Eclipse** aparece `Missing artifact org.apache.commons:commons-lang3:jar:3.99.0` en el `pom.xml`. En `App.java` puede salir `The import org.apache cannot be resolved`, que es una consecuencia del mismo fallo.
- **Solución:** pon una versión que exista:

```xml
<dependency>
  <groupId>org.apache.commons</groupId>
  <artifactId>commons-lang3</artifactId>
  <version>3.12.0</version>
</dependency>
```

## 4. ej4-combinado

Tiene dos fallos, y el segundo no se ve en Maven hasta que se arregla el primero.

### Paso 1: versión de Java

- **Mensaje aproximado:**

```
[ERROR] ... Fatal error compiling: invalid target release: 11
```

- **Solución:** cambia `maven.compiler.source` y `maven.compiler.target` a `1.8`, igual que en ej2.

### Paso 2: código posterior a Java 8

- **Fallo esperado:** `var` es de Java 10 y `String.isBlank()` es de Java 11.
- **Mensaje aproximado en Maven install:**

```
[ERROR] COMPILATION ERROR :
[ERROR] .../Calculadora.java: cannot find symbol
  symbol:   class var
[ERROR] .../App.java: cannot find symbol
  symbol:   class var
[ERROR] .../App.java: cannot find symbol
  symbol:   method isBlank()
  location: variable titulo of type java.lang.String
```

- **En Eclipse:** `var cannot be resolved to a type` y `The method isBlank() is undefined for the type String`.
- **Solución:** hay 5 usos de `var` y 1 de `isBlank()`:

| Archivo | Antes | Después |
|---|---|---|
| `Calculadora.java` | `var total = 0;` | `int total = 0;` |
| `App.java` | `var calculadora = new Calculadora();` | `Calculadora calculadora = new Calculadora();` |
| `App.java` | `var suma = calculadora.sumar(10, 4);` | `int suma = calculadora.sumar(10, 4);` |
| `App.java` | `var resta = calculadora.restar(10, 4);` | `int resta = calculadora.restar(10, 4);` |
| `App.java` | `var media = calculadora.media(10, 4);` | `double media = calculadora.media(10, 4);` |
| `App.java` | `if (!titulo.isBlank()) {` | `if (!titulo.trim().isEmpty()) {` |

## Resultado final en los cuatro proyectos

Maven install termina con `Tests run: 3, Failures: 0, Errors: 0, Skipped: 0` y `BUILD SUCCESS`. Al ejecutar `App`:

```
Resultados de la calculadora
Suma: 14
Resta: 6
Media: 7.0
```
