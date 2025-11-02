# infraestrutura-cloud-formation
Desafio DIO
🚀 Projeto: Infraestrutura Automatizada com AWS CloudFormation
🧩 Descrição

Este projeto demonstra como criar uma infraestrutura básica na AWS de forma automatizada, utilizando o serviço AWS CloudFormation.
A stack cria uma VPC, uma sub-rede pública, um Internet Gateway, um Security Group e uma instância EC2 — tudo configurado via código (IaC).

🧱 Arquitetura Simplificada
[Internet]
     │
[Internet Gateway]
     │
[Route Table]
     │
[Subnet Pública]
     │
[Security Group]
     │
[Instância EC2]

⚙️ Recursos Criados
Recurso	Função
VPC	Rede virtual para os recursos da AWS
Sub-rede pública	Permite IP público e acesso à Internet
Internet Gateway	Conecta a VPC à Internet
Route Table	Define rotas para tráfego externo
Security Group	Permite acesso SSH (porta 22) e HTTP (porta 80)
Instância EC2	Servidor Linux (Amazon Linux 2) acessível via IP público
📄 Template CloudFormation (template.yaml)

Abaixo está o código completo para criar a infraestrutura.

AWSTemplateFormatVersion: "2010-09-09"
Description: "Infraestrutura simples com EC2 e rede pública - Projeto CloudFormation"

Parameters:
  KeyName:
    Description: Nome do par de chaves EC2 existente (para acesso SSH)
    Type: AWS::EC2::KeyPair::KeyName

  InstanceType:
    Description: Tipo da instância EC2
    Type: String
    Default: t2.micro
    AllowedValues:
      - t2.micro
      - t3.micro
      - t3.small

Resources:
  # Criação da VPC
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - Key: Name
          Value: SimpleVPC

  # Sub-rede pública
  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: 10.0.1.0/24
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: PublicSubnet

  # Internet Gateway
  InternetGateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags:
        - Key: Name
          Value: SimpleIGW

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

  # Tabela de rotas
  RouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: PublicRouteTable

  Route:
    Type: AWS::EC2::Route
    DependsOn: AttachGateway
    Properties:
      RouteTableId: !Ref RouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway

  SubnetRouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet
      RouteTableId: !Ref RouteTable

  # Security Group
  InstanceSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Permitir SSH e HTTP
      VpcId: !Ref VPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
      Tags:
        - Key: Name
          Value: SimpleSG

  # Instância EC2
  EC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !Ref InstanceType
      KeyName: !Ref KeyName
      ImageId: ami-0c55b159cbfafe1f0  # Amazon Linux 2 - us-east-1
      NetworkInterfaces:
        - AssociatePublicIpAddress: true
          DeviceIndex: 0
          SubnetId: !Ref PublicSubnet
          GroupSet:
            - !Ref InstanceSecurityGroup
      Tags:
        - Key: Name
          Value: SimpleEC2

Outputs:
  InstanceId:
    Description: ID da instância criada
    Value: !Ref EC2Instance
  PublicIP:
    Description: Endereço IP público da instância
    Value: !GetAtt EC2Instance.PublicIp
  VPCId:
    Description: ID da VPC
    Value: !Ref VPC

🚀 Como Executar o Projeto
1️⃣ Criar o arquivo

Salve o código acima em um arquivo chamado template.yaml.

2️⃣ Acessar o Console AWS

Entre em: https://console.aws.amazon.com/cloudformation

3️⃣ Criar a Stack

Clique em Create Stack → With new resources (standard);

Escolha Upload a template file e selecione o template.yaml;

Clique em Next e preencha:

Stack name: InfraSimplesStack

KeyName: sua chave EC2 existente

InstanceType: (ex: t2.micro)

Continue e clique em Create Stack.

4️⃣ Acompanhar a Criação

Vá em Events e aguarde até o status CREATE_COMPLETE.

Os recursos (VPC, Subnet, EC2, etc.) serão criados automaticamente.

5️⃣ Acessar a Instância

Vá até o serviço EC2 → Instances

Copie o Public IP exibido

Conecte via SSH:

ssh -i "sua-chave.pem" ec2-user@<IP_PUBLICO>


(Opcional) Instale um servidor web:

sudo yum install httpd -y
sudo systemctl start httpd
echo "Infraestrutura criada com CloudFormation!" | sudo tee /var/www/html/index.html


Agora, acesse http://<IP_PUBLICO> no navegador 🌐

🧹 Limpeza (para evitar custos)

Quando terminar os testes, exclua a stack no CloudFormation:

aws cloudformation delete-stack --stack-name InfraSimplesStack


Isso removerá automaticamente todos os recursos criados.

💡 Insights e Aprendizados

CloudFormation é declarativo — você descreve o que quer e a AWS cria tudo automaticamente;

É possível versionar a infraestrutura no GitHub e reproduzir em qualquer conta AWS;

Cada execução é rastreável e segura, com logs no CloudFormation → Events;

Reduz erros humanos e facilita a padronização de ambientes.

📘 Conclusão

Este projeto demonstra o poder da Infraestrutura como Código (IaC) com o AWS CloudFormation.
Com apenas um arquivo YAML, criamos toda uma estrutura de rede e uma instância EC2 funcional, pronta para servir aplicações.
