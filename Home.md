Bienvenido al wiki. Pasos:

## Preparación
Crear un directorio con los siguientes archivos:
* config.xlsx (archivo de configuración de la herramienta)
* clientes_quickbooks.xlsx  (clientes exportados desde quickbooks)
* facturas_quickbooks.xlsx  (todas las facturas del último año exportadas de quickbooks)
* banco_bac.xlsx (archivo opcional que contiene los estados de cuenta del último mes)
* banco_bcr.xlsx (archivo opcional que contiene los estados de cuenta del último mes)
* banco_bn.xlsx (archivo opcional que contiene los estados de cuenta del último mes)

## Abrir terminal

Abrir en windows la aplicación **PowerShell**

## Procesar estados de cuenta de los bancos

Ejecutar el comando:  `procesar_bancos.py <ruta del directorio con los archivos de entrada>`

## Generar nuevas facturas

Ejecutar el comando:  `procesar_facturas.py <ruta del directorio con los archivos de entrada>`