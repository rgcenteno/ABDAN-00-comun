# Plantilla CloudFormation VPC-ABDAN

## Introducción

Esta [plantilla](script/vpc-abdan.yaml) nos permitirá desplegar rápidamente una VPC llamada vpc-abdan (podrías cambiar el nombre simplemente sobreescribiendo el parámetro `VpcName` como puedes ver en el ejemplo `2b`). 

Para minimizar costes la plantilla **nos permite seleccionar si queremos desplegar un NAT Gateway o no**. En el ejemplo 2c puedes ver como modificar ese valor. Recuerda que el NAT GW tiene un coste diario mayor de 1€.

Esta plantilla funciona en la mayoría de regiones de AWS, en la imagen se muestra el resultado de despliegue en la región us-east-1.

![image](img/arquitectura-vpc-abdan-nat.svg)

## Consideraciones antes de desplegar

Recuerda cambiar:

- `vpc-abdan.yaml` por el nombre de tu fichero

- `us-east-1` por la región de despliegue

- `$stackname` por el stack creado o por el nombre que quieras dar a tu stack.

!!! warning "Sobre los costes"
    Recuerda que el NAT Gateway tiene un coste incluso aunque el laboratorio esté parado. Si tu práctica no necesita el NAT Gateway, despliega o actualiza la práctica con el **comando 2c** para eliminarlo.

    Si vas a estar tiempo sin trabajar con el entorno y tienes una práctica a medias, plantéate actualizar la pila con el **comando 2c** antes de apagar el entorno y cuando vuelvas a trabajar, ejecutas el comando cambiando el `false` por `true` para que todo vuelva a funcionar como anteriormente.

## Operativa mediante línea de comandos

Puedes utilizar CloudShell para ejecutar los comandos de despliegue. Antes de ejecutar un comando, recuerda subir el archivo yaml pulsando en el botón superior izquierdo *"Acciones" > "Cargar Archivo"*.

### 1. Validar la plantilla

```sh
aws cloudformation validate-template \
    --template-body file://vpc-abdan.yaml \
    --region us-east-1
```

### 2. Desplegar (crea el stack o lo actualiza si ya existe)

Todos los subcomandos 2, crean la plantilla si no existe o la actualizan. Esto es muy útil si queremos añadir o eliminar algún elemento sobre un stack ya creado.

```sh
aws cloudformation deploy \
    --template-file vpc-abdan.yaml \
    --stack-name $stackname \
    --region us-east-1
```

### 2b. Desplegar cambiando algún parámetro

```sh
aws cloudformation deploy \
    --template-file vpc-abdan.yaml \
    --stack-name $stackname \
    --parameter-overrides VpcName=vpc-prueba VpcCidr=10.1.0.0/16 \
    --region us-east-1
```

### 2c. Desplegar evitando la creación del NAT Gateway en la plantilla

```sh
aws cloudformation deploy \
    --template-file vpc-abdan.yaml \
    --stack-name $stackname \
    --parameter-overrides CrearNatGateway=false \
    --region us-east-1
```

### 3. Ver las salidas (IDs de los recursos)

```sh
aws cloudformation describe-stacks \
    --stack-name $stackname \
    --query 'Stacks[0].Outputs' \
    --output table \
    --region us-east-1
```

### 4. Si algo falla, ver los eventos

```sh
aws cloudformation describe-stack-events \
    --stack-name $stackname \
    --query 'StackEvents[?contains(ResourceStatus,`FAILED`)].[LogicalResourceId,ResourceStatusReason]' \
    --output table \
    --region us-east-1
```

### 5. Borrar todo (NAT y EIP incluidos)

```sh
aws cloudformation delete-stack --stack-name $stackname --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name $stackname --region us-east-1
```
