# Firmador de Kleine Hassler Basado en QuijoteLuiFirmador
Aplicación para firmar un archivo XML (Comprobante Electrónico - SRI Ecuador)

Aplica para firmar facturas, comprobantes de retención, guías de remisión, notas
de crédito y notas de débito de Ecuador.

### Para compilar y generar el archivo QuijoteLuiFirmador-2.1.jar
```
ant

```
### Comando en terminal para subir al repositorio Maven Local (Linux\Mac)
```
mvn install:install-file -Dfile=./dist/QuijoteLuiFirmador-2.1.jar -DgroupId=com.quijotelui.firmador -DartifactId=QuijoteLuiFirmador -Dversion=2.1 -Dpackaging=jar
```
### Comando en terminal para subir al repositorio Maven Local (Windows)
```
cd .\dist\
mvn install:install-file "-Dfile=QuijoteLuiFirmador-2.1.jar" "-DgroupId=com.quijotelui.firmador" "-DartifactId=QuijoteLuiFirmador" "-Dversion=2.1" "-Dpackaging=jar"
```

#### Documentación
https://www.allku.expert/firmar-un-comprobante-electronico-segun-los-parametros-del-sri-en-ecuador/


//exec("java -Dfile.encoding=UTF-8 -jar QuijoteLuiFirmador-2.1.jar prueba001.xml firma1.p12 DAVID2100 SEC_DATA", $o);
// java -Dfile.encoding=UTF-8 -jar firmador.jar prueba001.xml 2100701354001.p12 William2025T CORPNEWBEST

Firmador de Kleine