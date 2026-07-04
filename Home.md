# Networking AWS Global Accelerator — Enrutamiento global con IP anycast

## Objetivo

Configurar **AWS Global Accelerator** delante de dos endpoints, entender el concepto de **IP Anycast** y por qué resuelve un problema que ni siquiera Route 53 Latency puede resolver del todo, y comparar directamente el comportamiento de Global Accelerator frente a la práctica anterior de Route 53 con políticas avanzadas.

## El problema que Route 53 Latency NO resuelve del todo

Con Route 53 Latency, la resolución DNS decide **qué IP devolver** según la latencia estimada — pero una vez que el cliente recibe esa IP, **la sigue usando durante todo el TTL del registro**, sin importar si las condiciones de red cambian mientras tanto (una región empieza a degradarse, un enlace se satura). Además, cada cliente en el mundo, al resolver el mismo nombre DNS, puede terminar hablando con servidores DNS recursivos distintos, en ubicaciones distintas — lo que a veces produce decisiones de enrutamiento subóptimas para el usuario final, un problema conocido de la resolución DNS tradicional.

**Global Accelerator no resuelve esto con DNS en absoluto.** En su lugar, asigna **direcciones IP estáticas de tipo Anycast**, anunciadas simultáneamente desde múltiples ubicaciones de la red troncal global de AWS. El cliente se conecta siempre a la **misma IP**, pero el propio enrutamiento de internet (BGP Anycast) lleva ese tráfico hasta el **punto de entrada (edge location) de AWS más cercano a ese cliente concreto** — y desde ahí, el tráfico viaja por la **red privada de AWS**, no por la internet pública, hasta el endpoint real (ALB, NLB, IP de EC2) que tenga mejor salud y rendimiento en ese momento.

## Route 53 Latency vs. Global Accelerator — la comparación central de esta práctica

| | Route 53 Latency | Global Accelerator |
|---|---|---|
| Mecanismo | DNS — resuelve a una IP distinta según latencia estimada | IP Anycast — misma IP siempre, el enrutamiento de red decide el camino |
| IP que ve el cliente | Puede cambiar según la resolución DNS | **Siempre la misma**, fija, sin importar desde dónde te conectes |
| Ruta del tráfico tras la conexión inicial | Por internet pública hasta el destino | Por la **red troncal privada de AWS** desde el punto de entrada más cercano |
| Afectado por caché DNS/TTL | Sí — un TTL alto retrasa la reacción a cambios | No — al ser IP fija, la conmutación de tráfico es instantánea a nivel de red |
| Failover | Requiere esperar a que expire el TTL y se re-resuelva | Automático y prácticamente inmediato, gestionado a nivel de red |
| Coste | Más económico (parte del coste base de Route 53) | Adicional — cobra por IP fija asignada + por GB transferido |

**La conclusión que hay que interiorizar:** Global Accelerator no es "Route 53 pero mejor" en todos los casos — es una herramienta con coste adicional que se justifica cuando se necesita **IP fija** (por ejemplo, para whitelisting de firewalls corporativos de clientes, que no aceptan rangos de IP variables de DNS) y/o **el menor tiempo de failover posible**, aprovechando la red privada de AWS en vez de la internet pública para el tránsito.

## Arquitectura de la práctica

```
                    IP Anycast Estatica (2 IPs fijas, siempre las mismas)
                              │
                    ┌─────────┴─────────┐
                    │  Accelerator       │
                    │  (red troncal AWS) │
                    └─────────┬─────────┘
                              │
                 ┌────────────┴────────────┐
                 │                          │
          Listener (puerto 80)
                 │
        ┌────────┴────────┐
        │                  │
   Endpoint Group      Endpoint Group
   "eu-west-1"          "eu-west-1-b"     (misma region fisica, distinta etiqueta,
        │                  │               igual que en la practica de Route 53)
   ALB / Instancia-A   ALB / Instancia-B
```

## Paso 1: Plantilla CloudFormation

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: >
  Modulo 9 - Practica 4: AWS Global Accelerator - enrutamiento global con IP anycast.

Resources:

  Practica4Vpc:
    Type: 'AWS::EC2::VPC'
    Properties:
      CidrBlock: '10.140.0.0/16'
      EnableDnsSupport: true
      EnableDnsHostnames: true

  PublicSubnetA:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref Practica4Vpc
      CidrBlock: '10.140.1.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: true

  PublicSubnetB:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref Practica4Vpc
      CidrBlock: '10.140.2.0/24'
      AvailabilityZone: !Select [1, !GetAZs '']
      MapPublicIpOnLaunch: true

  InternetGateway:
    Type: 'AWS::EC2::InternetGateway'

  AttachGateway:
    Type: 'AWS::EC2::VPCGatewayAttachment'
    Properties:
      VpcId: !Ref Practica4Vpc
      InternetGatewayId: !Ref InternetGateway

  RouteTable:
    Type: 'AWS::EC2::RouteTable'
    Properties:
      VpcId: !Ref Practica4Vpc

  RouteInternet:
    Type: 'AWS::EC2::Route'
    DependsOn: AttachGateway
    Properties:
      RouteTableId: !Ref RouteTable
      DestinationCidrBlock: '0.0.0.0/0'
      GatewayId: !Ref InternetGateway

  SubnetARouteAssoc:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PublicSubnetA
      RouteTableId: !Ref RouteTable

  SubnetBRouteAssoc:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref PublicSubnetB
      RouteTableId: !Ref RouteTable

  WebSecurityGroup:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'Permite HTTP desde internet (Global Accelerator llega via esta ruta)'
      VpcId: !Ref Practica4Vpc
      SecurityGroupIngress:
        - IpProtocol: 'tcp'
          FromPort: 80
          ToPort: 80
          CidrIp: '0.0.0.0/0'

  InstanceRole:
    Type: 'AWS::IAM::Role'
    Properties:
      RoleName: 'Modulo9-Practica4-InstanceRole'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: 'ec2.amazonaws.com'
            Action: 'sts:AssumeRole'
      ManagedPolicyArns:
        - 'arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore'

  InstanceProfile:
    Type: 'AWS::IAM::InstanceProfile'
    Properties:
      Roles:
        - !Ref InstanceRole

  ## ============================================
  ## Instancia A (endpoint 1)
  ## ============================================
  InstanceA:
    Type: 'AWS::EC2::Instance'
    Properties:
      ImageId: '{{resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64}}'
      InstanceType: 't3.micro'
      IamInstanceProfile: !Ref InstanceProfile
      SubnetId: !Ref PublicSubnetA
      SecurityGroupIds:
        - !GetAtt WebSecurityGroup.GroupId
      Tags:
        - Key: Name
          Value: 'Modulo9-Practica4-Instancia-A'
      UserData:
        Fn::Base64: |
          #!/bin/bash
          dnf install -y nginx
          echo "<h1>Respuesta desde Instancia A</h1>" > /usr/share/nginx/html/index.html
          echo "OK" > /usr/share/nginx/html/health
          systemctl enable nginx
          systemctl start nginx

  ## ============================================
  ## Instancia B (endpoint 2)
  ## ============================================
  InstanceB:
    Type: 'AWS::EC2::Instance'
    Properties:
      ImageId: '{{resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64}}'
      InstanceType: 't3.micro'
      IamInstanceProfile: !Ref InstanceProfile
      SubnetId: !Ref PublicSubnetB
      SecurityGroupIds:
        - !GetAtt WebSecurityGroup.GroupId
      Tags:
        - Key: Name
          Value: 'Modulo9-Practica4-Instancia-B'
      UserData:
        Fn::Base64: |
          #!/bin/bash
          dnf install -y nginx
          echo "<h1>Respuesta desde Instancia B</h1>" > /usr/share/nginx/html/index.html
          echo "OK" > /usr/share/nginx/html/health
          systemctl enable nginx
          systemctl start nginx

  ## ============================================
  ## BASTION - para probar la IP anycast desde dentro de la VPC
  ## ============================================
  BastionSecurityGroup:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'SG del bastion - solo SSM'
      VpcId: !Ref Practica4Vpc

  BastionInstance:
    Type: 'AWS::EC2::Instance'
    Properties:
      ImageId: '{{resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64}}'
      InstanceType: 't3.micro'
      IamInstanceProfile: !Ref InstanceProfile
      SubnetId: !Ref PublicSubnetA
      SecurityGroupIds:
        - !GetAtt BastionSecurityGroup.GroupId
      Tags:
        - Key: Name
          Value: 'Modulo9-Practica4-Bastion'

  ## ============================================
  ## GLOBAL ACCELERATOR
  ## ============================================
  Accelerator:
    Type: 'AWS::GlobalAccelerator::Accelerator'
    Properties:
      Name: 'Modulo9-Practica4-Accelerator'
      Enabled: true
      IpAddressType: 'IPV4'

  Listener:
    Type: 'AWS::GlobalAccelerator::Listener'
    Properties:
      AcceleratorArn: !Ref Accelerator
      Protocol: 'TCP'
      PortRanges:
        - FromPort: 80
          ToPort: 80

  ## Endpoint Group: agrupa los endpoints con sus pesos de trafico
  EndpointGroup:
    Type: 'AWS::GlobalAccelerator::EndpointGroup'
    Properties:
      ListenerArn: !Ref Listener
      EndpointGroupRegion: !Ref 'AWS::Region'
      HealthCheckProtocol: 'HTTP'
      HealthCheckPath: '/health'
      HealthCheckPort: 80
      HealthCheckIntervalSeconds: 10
      ThresholdCount: 3
      EndpointConfigurations:
        - EndpointId: !Ref InstanceA
          Weight: 128
        - EndpointId: !Ref InstanceB
          Weight: 128

Outputs:
  AcceleratorDnsName:
    Value: !GetAtt Accelerator.DnsName
  BastionInstanceId:
    Value: !Ref BastionInstance
  InstanceAId:
    Value: !Ref InstanceA
  InstanceBId:
    Value: !Ref InstanceB
```

**Puntos clave de la plantilla:**

- **`Accelerator` no lleva ninguna dirección IP explícita** — AWS asigna automáticamente **dos IPs Anycast estáticas** al crear el recurso (siempre dos, para redundancia entre las dos redes troncales de AWS), y no se pueden elegir manualmente salvo que se traiga un rango de IP propio (`BYOIP`, fuera del alcance de esta práctica introductoria).
- **`EndpointConfigurations` con `EndpointId: !Ref InstanceA`** — Global Accelerator puede apuntar directamente a **instancias EC2** (como aquí, por simplicidad), o a ALB/NLB/EIP en un diseño más realista de producción; el endpoint puede estar en cualquier región soportada, y de hecho el verdadero valor del servicio se nota cuando los endpoints están en regiones geográficamente distintas.
- **`Weight: 128` en ambos endpoints** — igual que ocurre con Route 53 Weighted, los pesos no necesitan sumar ningún total específico; con el mismo peso en ambos, el reparto es 50/50.
- **`HealthCheckProtocol`/`HealthCheckPath`** dentro del `EndpointGroup` — Global Accelerator tiene su **propio mecanismo de health check integrado**, distinto del de Route 53 (no reutiliza `AWS::Route53::HealthCheck`); cualquier endpoint que falle este chequeo se retira automáticamente del reparto de tráfico.

## Paso 2: Desplegar

```bash
aws cloudformation deploy --template-file modulo9-practica4-global-accelerator.yaml --stack-name Modulo9-Practica4-GA --capabilities CAPABILITY_NAMED_IAM --region eu-west-1
```

⏱️ Global Accelerator tarda más que la mayoría de recursos en desplegarse por completo (propagación de la IP Anycast por toda la red troncal de AWS) — espera 5-10 minutos tras que CloudFormation reporte `CREATE_COMPLETE`.

## Paso 3: Obtén las IPs Anycast estáticas asignadas

```bash
ACCELERATOR_ARN=$(aws globalaccelerator list-accelerators --region us-west-2 --query "Accelerators[?Name=='Modulo9-Practica4-Accelerator'].AcceleratorArn" --output text)

aws globalaccelerator describe-accelerator --accelerator-arn $ACCELERATOR_ARN --region us-west-2 --query "Accelerator.IpSets[*].IpAddresses"
```

> ⚠️ **Detalle importante:** la API de Global Accelerator **siempre se gestiona desde `us-west-2`**, sin importar en qué región estén los recursos/endpoints reales — es una particularidad del servicio (su plano de control es global y vive físicamente en esa región), aunque los endpoints de esta práctica estén en `eu-west-1`.

Deberían obtenerse dos direcciones IP fijas, algo como `75.2.x.x` y `99.83.x.x` — estas son las IPs Anycast que **nunca cambiarán** mientras el Accelerator exista.

## Paso 4: Conéctate al bastion y prueba el acceso a través de la IP Anycast

```bash
BASTION_ID=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica4-GA --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='BastionInstanceId'].OutputValue" --output text)

aws ssm start-session --target $BASTION_ID --region eu-west-1
```

Dentro del bastion, usa una de las IPs obtenidas en el Paso 3:

```bash
curl http://<IP_ANYCAST_1>
curl http://<IP_ANYCAST_2>
```

Ambas deberían responder — a pesar de ser dos IPs distintas, ambas llevan hasta el mismo Accelerator y, desde ahí, hasta uno de los dos endpoints sanos.

## Paso 5: Verifica el reparto de tráfico entre los dos endpoints

```bash
for i in {1..20}; do
  curl -s http://<IP_ANYCAST_1>
done | sort | uniq -c
```

Debería verse una mezcla de "Respuesta desde Instancia A" y "Respuesta desde Instancia B", en proporción aproximadamente igual (ambos pesos son `128`).

## Paso 6: Verifica el estado de salud de los endpoints

```bash
LISTENER_ARN=$(aws globalaccelerator list-listeners --accelerator-arn $ACCELERATOR_ARN --region us-west-2 --query "Listeners[0].ListenerArn" --output text)

ENDPOINT_GROUP_ARN=$(aws globalaccelerator list-endpoint-groups --listener-arn $LISTENER_ARN --region us-west-2 --query "EndpointGroups[0].EndpointGroupArn" --output text)

aws globalaccelerator describe-endpoint-group --endpoint-group-arn $ENDPOINT_GROUP_ARN --region us-west-2 --query "EndpointGroup.EndpointDescriptions[*].{Endpoint:EndpointId,Estado:HealthState}"
```

## Paso 7: El ejercicio central — simula la caída de un endpoint y observa el failover

Conéctate a Instancia-A (en otra sesión, no en el bastion) y detén nginx:

```bash
INSTANCE_A_ID=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica4-GA --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='InstanceAId'].OutputValue" --output text)

aws ssm start-session --target $INSTANCE_A_ID --region eu-west-1
```

```bash
sudo systemctl stop nginx
exit
```

Espera unos segundos (el `HealthCheckIntervalSeconds: 10` con `ThresholdCount: 3` implica unos 30 segundos para detectar el fallo) y vuelve al bastion:

```bash
aws globalaccelerator describe-endpoint-group --endpoint-group-arn $ENDPOINT_GROUP_ARN --region us-west-2 --query "EndpointGroup.EndpointDescriptions[*].{Endpoint:EndpointId,Estado:HealthState}"
```

Instancia-A debería aparecer como `UNHEALTHY`. Ahora repite las peticiones:

```bash
for i in {1..10}; do
  curl -s http://<IP_ANYCAST_1>
done | sort | uniq -c
```

**Todo el tráfico debería ir ahora exclusivamente a Instancia B** — la misma IP Anycast de siempre, sin ningún cambio de configuración por parte del cliente, pero el tráfico ya no llega al endpoint caído.

## Paso 8: Compara la velocidad de reacción con Route 53

Este es el punto de comparación más importante: en una práctica equivalente con Route 53 Failover, el failover depende de que el TTL expire y el cliente vuelva a resolver DNS — con un `TTL` optimista de 10 segundos, tarda en torno a 1.5-2 minutos en propagarse completamente. Aquí, el "failover" ni siquiera es tal en el sentido tradicional: **la IP nunca cambia**; lo que cambia es a qué endpoint decide enrutar el Accelerator por debajo, y ese cambio se refleja en la siguiente petición TCP, sin esperar a ninguna caché de DNS.

## Restaura el servicio

```bash
aws ssm start-session --target $INSTANCE_A_ID --region eu-west-1
```
```bash
sudo systemctl start nginx
exit
```

## Paso 9: Limpieza

```bash
aws cloudformation delete-stack --stack-name Modulo9-Practica4-GA --region eu-west-1
aws cloudformation describe-stacks --stack-name Modulo9-Practica4-GA --region eu-west-1
```

> ⚠️ Global Accelerator puede tardar varios minutos adicionales en eliminarse por completo (retirada de la IP Anycast de la red troncal global) — si el `delete-stack` parece tardar mucho más que otras prácticas, es un comportamiento esperado del servicio, no un error.

