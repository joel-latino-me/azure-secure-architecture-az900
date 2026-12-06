# ☁️ Arquitetura Cloud Segura e Governação na Microsoft Azure (AZ-900)

## 📋 Objetivo do Projeto
Desenhar, implementar e validar uma infraestrutura base na Microsoft Azure aplicando boas práticas de arquitetura cloud, segmentação de rede, segurança perimetral, alojamento gerido (PaaS) e controlo financeiro (FinOps), com foco na otimização de recursos e custo zero.

---

## 🛠️ Serviços Azure Utilizados
* **Azure Resource Manager (Resource Groups):** Isolamento lógico e gestão centralizada do ciclo de vida dos recursos (`RG-Portfolio-AZ900`).
* **Azure Cost Management (Budgets):** Criação de orçamentos e alertas automatizados para monitorização preventiva de gastos.
* **Azure Virtual Network (VNet):** Segmentação da rede privada em sub-redes distintas para isolamento de tráfego.
* **Network Security Groups (NSG):** Controlo de tráfego de entrada através de regras de firewall stateful.
* **Azure App Service (Tier Gratuito F1):** Alojamento de aplicação web gerida (PaaS) com HTTPS nativo.

---

## 🚀 Etapas Implementadas e Evidências

### 1. Governação e Controlo de Custos (FinOps)
Antes de provisionar qualquer infraestrutura, foi configurado um orçamento mensal (`Alerta-Laboratorio`) no **Azure Cost Management** com alertas automáticos por e-mail ao atingir 50% do limite definido, garantindo visibilidade e prevenção de custos inesperados.

<img width="935" height="216" alt="image" src="https://github.com/user-attachments/assets/4de5c8b8-c905-4274-8436-415fefa4e916" />


---

### 2. Segmentação de Rede Virtual (VNet)
Criação da rede virtual `VNET-Portfolio` (região *Spain Central*), segmentada em duas sub-redes para separar recursos expostos à internet de cargas de trabalho internas:
* **`Subnet-Publica` (`10.0.0.0/24`):** Destinada a serviços acessíveis externamente.
* **`Subnet-Privada` (`10.0.1.0/24`):** Isolada para recursos internos e bases de dados.

<img width="886" height="314" alt="image" src="https://github.com/user-attachments/assets/fc038a92-d90f-4d28-aafd-9018041ea7c8" />


---

### 3. Segurança Perimetral com Network Security Group (NSG)
Implementação do grupo de segurança `NSG-Publico` associado à `Subnet-Publica`, configurando uma regra de entrada personalizada (`Permitir-HTTP`, prioridade `100`) para autorizar estritamente o tráfego web na **porta TCP 80**, bloqueando acessos não autorizados por omissão.

<img width="886" height="231" alt="image" src="https://github.com/user-attachments/assets/94796666-2ccd-44e7-8991-b80b316b4da4" />


---

### 4. Alojamento Web PaaS (Azure App Service)
Provisionamento de uma instância **Azure Web App** em ambiente Linux (Runtime Python 3.12) no plano **Gratuito F1**, validando a disponibilidade pública da aplicação através do domínio predefinido `.azurewebsites.net` com certificado SSL/HTTPS ativo.

<img width="886" height="428" alt="image" src="https://github.com/user-attachments/assets/e6b12ef7-b417-4aac-8874-aabdf6ec363a" />


---

## 🧹 Gestão do Ciclo de Vida (Cleanup)
Após a validação funcional e recolha de evidências, todo o grupo de recursos (`RG-Portfolio-AZ900`) foi eliminado de forma centralizada através do Azure Resource Manager, assegurando que nenhum recurso permaneceu ativo desnecessariamente e mantendo o custo final da operação em **0,00 €**.

---

## 💡 Principais Competências Demonstradas
* Aplicação prática dos conceitos fundamentais da certificação **Microsoft Certified: Azure Fundamentals (AZ-900)**.
* Diferenciação entre modelos de serviço **IaaS** (configuração de VNets, sub-redes e NSGs) e **PaaS** (Azure App Service).
* Implementação de práticas de **FinOps** e gestão segura do ciclo de vida de recursos na cloud.

