# 🚀 AWS - CloudFormation — Desafio DIO

Este projeto faz parte do desafio **"Implementação de Stack com AWS CloudFormation"** da DIO.  
O objetivo é aplicar os conceitos aprendidos nas aulas e documentar o processo de criação de templates na AWS.

---

Estou iniciando minha jornada no mundo da **nuvem e automação de processos**, e este projeto representa um passo importante na consolidação dos meus estudos com AWS.

---

## ☁️ Conceitos Importantes

### 🧩 AWS CloudFormation
O **AWS CloudFormation** é um serviço que permite criar e gerenciar recursos de nuvem de forma **automatizada e reprodutível**, utilizando código.  
Com ele, é possível descrever toda a infraestrutura em um arquivo **YAML** ou **JSON**, e o serviço cria automaticamente os recursos definidos, como **instâncias EC2, VPCs e Security Groups**.

### 🔒 Firewall (Security Group)
O **Security Group** funciona como um **firewall virtual** na AWS, controlando o tráfego de entrada e saída da instância EC2.  
No projeto, ele foi configurado para:
- Permitir conexões **HTTP (porta 80)**, garantindo o acesso público ao site;  
- (Opcional) Permitir conexões **SSH (porta 22)**, para administração remota.

### 🌐 Apache
O **Apache HTTP Server** é um software open source utilizado para **hospedar e servir páginas web**.  
No projeto, ele foi instalado dentro da instância EC2 para disponibilizar o conteúdo via navegador, através da porta 80.

### 🖥️ AWS Management Console
O **AWS Management Console** é a **interface gráfica da Amazon Web Services**, onde é possível visualizar, configurar e gerenciar todos os recursos criados, inclusive as stacks do CloudFormation.

---

## ⚙️ Tarefas Realizadas

Durante o desenvolvimento deste laboratório, foram executadas as seguintes etapas:

A parte mais importante do processo é fazer o acesso ao **CloudFormation**, que pode ser encontrado através da barra de pesquisa da AWS.

<img width="1315" height="867" alt="Captura de tela 2025-11-02 122753" src="https://github.com/user-attachments/assets/f84c3b2b-b666-4912-bee7-e249375edced" />

Após o acesso, criamos nossa **Stack**:

<img width="1555" height="228" alt="Captura de tela 2025-11-02 123041" src="https://github.com/user-attachments/assets/b3337205-4d80-4c94-a56d-86e5890b7ed7" />

Agora podemos seguir com o passo a passo técnico:

1. **Criação do Template YAML:**  
   - Desenvolvimento dos arquivos de configuração em **YAML** para automatizar a criação dos recursos.

2. **Criação da Instância EC2:**  
   - Template responsável por criar a **instância Amazon EC2**, que será usada como servidor principal.  
   🔗 [01-EC2.yaml](./01-EC2.yaml)

   <img width="2259" height="1562" alt="Captura de tela 2025-11-02 132703" src="https://github.com/user-attachments/assets/7ca4d792-8af7-47a1-ab5c-b7f094897075" />

3. **Instalação do Servidor Apache:**  
   - Script incluído no template para instalar e iniciar o **Apache HTTP Server** automaticamente.  
   🔗 [02-Apache.yaml](./02-Apache.yaml)

4. **Configuração do Firewall (Security Group):**  
   - Template que define as regras de acesso de rede (HTTP e SSH).  
   🔗 [03-Firewall.yaml](./03-Firewall.yaml)

5. **Validação pelo AWS Management Console:**  
   - Acompanhamento da criação dos recursos e validação do funcionamento da aplicação.

6. **Template Criado:**  
   <img width="3773" height="1176" alt="Captura de tela 2025-11-02 132149" src="https://github.com/user-attachments/assets/4eb47f89-c0a1-4530-a635-2c617cb4dcf9" />

---

## 🧠 Aprendizados

- Criação de infraestrutura automatizada usando **CloudFormation**;  
- Uso de arquivos **YAML** para descrever recursos na AWS;  
- Instalação e configuração automática do **Apache** em uma instância EC2;  
- Aplicação prática de conceitos de **IaC (Infrastructure as Code)**;  
- Configuração de **firewall (Security Groups)** para controle de tráfego;  
- Gerenciamento e validação de recursos via **AWS Management Console**.

---

## 💬 Considerações Finais

- Este desafio aumentou minha compreensão sobre a grandeza e o potencial da **AWS**;  
- A AWS oferece um conjunto completo de recursos: é possível não apenas criar uma máquina virtual, mas também **gerenciar, monitorar e otimizar** toda a infraestrutura;  
- Minhas maiores dificuldades foram entender alguns **termos técnicos** e **programar os templates em YAML**, mas sigo confiante — estou apenas começando minha trilha nesse novo mundo da nuvem 🌍.

---

## 🔗 Referências

- [Documentação AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)  
- [Documentação AWS Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)  
- [Guia Markdown GitHub](https://guides.github.com/features/mastering-markdown/)  
- [Formação Cloud Practitioner - DIO](https://www.dio.me)

---

👩‍💻 Desenvolvido como parte do desafio da **Digital Innovation One (DIO)**.
