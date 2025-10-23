# 🚀 Desafio DIO - AWS CloudFormation Automatizado

![AWS](https://img.shields.io/badge/AWS-CloudFormation-orange?logo=amazonaws)
![EC2](https://img.shields.io/badge/AWS-EC2-blue?logo=amazonec2)
![IaC](https://img.shields.io/badge/Infraestrutura%20como%20Código-IaC-success)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 📘 Sobre o Projeto

Este repositório contém a entrega do desafio **“Primeira Stack com AWS CloudFormation”**, proposto pela [Digital Innovation One (DIO)](https://www.dio.me/).  
O objetivo foi **automatizar a criação de uma instância EC2** na AWS utilizando o serviço **CloudFormation**, aplicando os conceitos de **Infraestrutura como Código (IaC)**.

O projeto demonstra como provisionar recursos de forma automatizada, segura e escalável através de um **template declarativo YAML**, eliminando a necessidade de configurações manuais no console da AWS.

---

## 🧩 Recursos Criados

Durante a execução da stack **DIO-CloudFormation-Automatizado**, foram criados automaticamente:

| Tipo de Recurso | ID Lógico | Status |
|------------------|------------|--------|
| 🖥️ EC2 Instance | `EC2Instance` | ✅ CREATE_COMPLETE |
| 🔒 Security Group | `EC2SecurityGroup` | ✅ CREATE_COMPLETE |

📡 **IP Público da Instância:** `54.226.80.69`

---

## ⚙️ Tecnologias Utilizadas

- **AWS CloudFormation** → Automação de infraestrutura  
- **Amazon EC2** → Instância virtual Linux  
- **AWS IAM** → Gerenciamento de permissões  
- **Infraestrutura como Código (IaC)** → Template declarativo e versionável  

---

## 🗂️ Estrutura do Projeto

```
DIO-CloudFormation-Automatizado/
├── template.yaml              # Template principal do CloudFormation (Infraestrutura como Código)
├── README.md                  # Documentação do projeto
└── images/                    # Imagens de evidência da execução
    ├── eventos.png            # Log de eventos da stack
    ├── recursos.png           # Recursos criados automaticamente
    └── saida.png              # Saída com informações da instância (ex: IP público)
```

---

## 📸 Evidências da Execução

### 📜 Eventos da Stack
![Eventos](./images/eventos.png)

### ⚙️ Recursos Criados
![Recursos](./images/recursos.png)

### 🌐 Saída (IP Público)
![Saída](./images/saida.png)

---

## 🧠 Conceitos Aplicados

- **Infraestrutura como Código (IaC)** → Controle e versionamento de infraestrutura.  
- **Automação Total** → Criação de EC2 e Security Group via CloudFormation.  
- **Reprodutibilidade** → A mesma stack pode ser recriada em diferentes contas/ambientes.  
- **Segurança e Escalabilidade** → Infraestrutura gerenciada pelo próprio código.

---

## 🧑‍💻 Autora

👩‍💻 **Larissa Pelissari**  
[![GitHub](https://img.shields.io/badge/GitHub-LariPelissari-black?logo=github)](https://github.com/LariPelissari)  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-laripelissari-blue?logo=linkedin)](https://www.linkedin.com/in/laripelissari/)

---

## 🌈 Resultado Final

✨ **Stack criada com sucesso:**  
✅ Status: `CREATE_COMPLETE`  
✅ Instância EC2 ativa e acessível  
✅ IP público gerado automaticamente via CloudFormation  

---

## 🧾 Licença

Este projeto está sob a **MIT License** — veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

> _“Automatizar é transformar complexidade em simplicidade — com código.”_ ☁️💡  
> — Projeto desenvolvido como parte do **Desafio AWS CloudFormation da DIO**.

