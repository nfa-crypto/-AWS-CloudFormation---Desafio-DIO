# 🚀 AWS - CloudFormation---Desafio-DIO
Este projeto faz parte do desafio **"Implementação Stack com AWS CloudFormation"** da DIO.   O objetivo é aplicar os conceitos aprendidos nas aulas e documentar o processo de criação de  Templates na AWS.
--
Estou iniciando minha jornada no mundo da nuvem e automação de processos, e este projeto representa um passo importante na consolidação dos meus estudos com AWS.

---
## ☁️ Conceitos Importantes

### 🧩 AWS CloudFormation
O **AWS CloudFormation**é um serviço de criação de Templates, subindo os recursos (V.M), através de codigos.
Com ele, é possível descrever toda a infraestrutura em um arquivo YAML ou JSON, e o serviço cria automaticamente os recursos definidos.

### 🔒 Firewall (Security Group)
O **Security Group** funciona como um **firewall virtual** na AWS, controlando o tráfego de entrada e saída da instância EC2.  
No projeto, ele foi configurado para:
- Permitir conexões **HTTP (porta 80)**, garantindo o acesso público ao site.  
  
### 🌐 Apache
O **Apache HTTP Server** é um software open source utilizado para **hospedar e servir páginas web**.  
No projeto, ele foi instalado dentro da instância EC2 para disponibilizar o conteúdo via navegador, através da porta 80.

### 🖥️ AWS Management Console
O **AWS Management Console** é a **interface gráfica da Amazon Web Services**, onde é possível visualizar, configurar e gerenciar todos os recursos criados, inclusive as stacks do CloudFormation.

--
## ⚙️ Tarefas Realizadas
Durante o desenvolvimento deste laboratório, foram executadas as seguintes etapas:

A parte mais importante do processo é fazer o acesso ao CloudFormation, o qual podemos acessar através da nossa barra de pesquisa da AWS.
<img width="1315" height="867" alt="Captura de tela 2025-11-02 122753" src="https://github.com/user-attachments/assets/f84c3b2b-b666-4912-bee7-e249375edced" />
E assim criamos nosso Stack.
<img width="1555" height="228" alt="Captura de tela 2025-11-02 123041" src="https://github.com/user-attachments/assets/b3337205-4d80-4c94-a56d-86e5890b7ed7" />

Agora podemos seguir com o nosso passo a passo.

1. **Criação do Template YAML:**  
   O arquivo foi elaborado em formato **YAML**, descrevendo toda a infraestrutura a ser criada no CloudFormation.
   <img width="2530" height="1185" alt="Captura de tela 2025-11-02 124646" src="https://github.com/user-attachments/assets/ff185c2e-8d97-4be5-8f70-50af19d275d8" />

3. **Criação da Stack no CloudFormation:**  
   Utilizando o **AWS CloudFormation**, depois de formartada de acordo com a necessidade do negocio, revisamos e então subimos nossa maquina.

4. **Criação da Instância EC2:**  
   Uma instância **Amazon EC2** foi criada para servir como servidor principal do ambiente.

5. **Instalação do Servidor Apache:**  
   A instalação e inicialização do **Apache HTTP Server** foram realizadas por meio de um script, inserido no template CloudFormation, permitindo hospedar uma página web de teste.

6. **Configuração do Firewall (Security Group):**  
   Foi criado um **Security Group**, que atua como um **firewall virtual**, responsável por controlar o tráfego de rede da instância EC2.  
   Nesta etapa, foram abertas as seguintes portas:
   - **Porta 22 (SSH):** para acesso remoto e manutenção da instância.  
   - **Porta 80 (HTTP):** para permitir acesso público ao servidor web Apache.

7. **Validação no AWS Management Console:**  
   A criação e o status da stack foram acompanhados através do **AWS Management Console**, confirmando o provisionamento correto de todos os recursos.

--
## 🧠 Aprendizados
- Criação de infraestrutura automatizada usando CloudFormation.  
- Uso de arquivos YAML para descrever recursos na AWS.  
- Instalação e configuração automática do Apache em uma EC2.  
- Aplicação prática de conceitos de **IaC (Infrastructure as Code)**.  
- Configuração de **firewall (Security Groups)** para controlar o tráfego de rede.  
- Gerenciamento e validação de recursos via AWS Management Console.

- 
