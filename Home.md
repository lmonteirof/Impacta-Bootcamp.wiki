``### **Objetivo**

Ajudar pequenas e médias empresas a migrar seus servidores de aplicação/serviços para nuvem para se adequarem ao novo cenário global do Home Office utilizando recursos automatizados, confiáveis e modernos de IaaC (Infrastructure as a Code) para uma entrega de serviço rápida e confiável.

### **Pré-requisitos de Infraestrutura**

Toda Infraestrutura já provisionada no provedor de serviço de nuvem pública, contendo: <br>
Servidor de domínio MS Active Directory <br>
Firewall virtualizado (VPN) <br>
 Servidor de monitoramento com Zabbix <br>

### **Escopo**

Usar o recurso de Workspace do Terraform para separar os ambientes dos clientes. <br>
Entregar um servidor com Sistema Operacional Windows Server 2022 com 80GB de disco, processador com 4 cores e 12GB de memória RAM, onde será instalada a publicada a aplicação através do serviço do Remote App que será acessado pelos usuários do cliente via VPN.
	
### **Critérios de aceite**

Entrega do Desenho da Infraestrutura <br>
Entrega do código do Terraform para Provisionar a máquina do cliente <br>

### **Tarefas**

Criar Desenho da Infraestrutura <br>
Criar Terraform básico para criar a Intancia EC2 <br>
Adicionar o SecuritGroup ao Terraform <br>

### **Terraform Workspace**

Para provisionar ambientes de diferentes clientes será utilizado Terraform Workspace, abaixo estão os comandos para gerenciamento: <br>
terraform workspace list - Utilizado para listar os Workspaces existentes no Terraform <br>
terraform workspace new “Nome” - Utilizado para criar novos Workspaces <br>
terraform workspace select “Nome” - Utilizado para selecionar Worspaces <br>

### **Fontes**

https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/workspaces_workspace  <br>
https://registry.terraform.io/providers/hashicorp/aws/latest/docs <br>
https://autoatendimento.contmatic.com.br/conteudo/1255#:~:text=Sistema%20Operacional,lentidão%20em%20processamento%20de%20rotinas. <br>
