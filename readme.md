# 🚀 Deploy do Jenkins e Configuração de Pipeline

## 📌 Visão Geral

Este documento descreve o processo de instalação, configuração e deploy do Jenkins, bem como os principais desafios enfrentados durante a implementação do ambiente e execução do pipeline de deploy de uma aplicação.

O objetivo deste guia é servir como referência para futuras implementações, garantindo padronização, rastreabilidade e maior agilidade na resolução de problemas.

---

## ⚙️ Pré-requisitos

Antes de iniciar a instalação do Jenkins, foi necessário garantir que o ambiente atendesse aos seguintes requisitos:

* Sistema operacional baseado em Linux (Ubuntu/Debian)
* Acesso administrativo (sudo/root)
* Conectividade com a internet para download de pacotes

Além disso, o Jenkins depende diretamente da plataforma Java para execução, tornando obrigatória a instalação dos seguintes componentes:

* **Java Virtual Machine (JVM)**
* **Java Development Kit (JDK)**

---

## ☕ Instalação do Java

A primeira etapa consistiu na instalação do Java, componente essencial para o funcionamento do Jenkins.

Foi realizada a instalação do JDK, que já inclui a JVM, garantindo compatibilidade com a versão mais recente do Jenkins.

Essa etapa é crítica, pois versões incompatíveis do Java podem causar falhas na inicialização do serviço ou comportamento inesperado durante a execução de pipelines.

---

## 🔐 Configuração de Repositório e Chave GPG

Durante a instalação do Jenkins, foi identificado um erro relacionado à verificação de assinatura dos pacotes.

Para corrigir esse problema, foi necessário:

1. Adicionar o repositório oficial do Jenkins
2. Atualizar/importar a **chave GPG válida para 2026**

Essa etapa garante que os pacotes instalados sejam confiáveis e não tenham sido adulterados, seguindo as boas práticas de segurança em gerenciamento de pacotes.

Sem essa configuração, o gerenciador de pacotes (APT) bloqueia a instalação por considerar o repositório não confiável.

---

## 🛠️ Instalação e Inicialização do Jenkins

Após a configuração do ambiente e das dependências, o Jenkins foi instalado com sucesso.

Em seguida, foram realizadas as seguintes ações:

* Inicialização do serviço Jenkins
* Acesso via interface web
* Configuração inicial (setup wizard)
* Instalação de plugins recomendados

Essa fase é importante para preparar o Jenkins para uso em pipelines de integração e entrega contínua (CI/CD).

---

## 🔄 Configuração do Pipeline e Problema com Branch

Durante a execução do pipeline de deploy, foi identificado um problema relacionado à branch do repositório.

O pipeline estava configurado para utilizar a branch padrão **master**, porém o repositório já utilizava o padrão moderno **main**.

Esse desalinhamento impedia o Jenkins de localizar o código correto, resultando em falha no processo de build e deploy.

### ✅ Solução aplicada

Foi realizada a atualização da configuração do pipeline para apontar corretamente para a branch **main**.

Após essa correção, o processo de deploy foi executado com sucesso.

---

## 📊 Lições Aprendidas

Durante esse processo, alguns pontos importantes foram reforçados:

* Validar previamente os pré-requisitos do ambiente
* Garantir compatibilidade entre versões de ferramentas (Java e Jenkins)
* Sempre verificar a validade de chaves GPG ao utilizar repositórios externos
* Confirmar a branch padrão do repositório antes de configurar pipelines
* Manter atenção a mudanças de padrões do mercado (ex: master → main)

---

## 🧠 Conclusão

A implementação do Jenkins evidenciou a importância de um processo estruturado de setup e validação.

Apesar dos desafios encontrados, todos os problemas foram solucionados com ajustes técnicos e boas práticas, resultando em um ambiente funcional e pronto para suportar processos de CI/CD.

Este documento pode ser utilizado como base para futuras implantações, reduzindo o tempo de setup e evitando erros já conhecidos.

---

## 📎 Próximos Passos (Sugestões)

* Implementar versionamento de pipelines (Jenkinsfile)
* Integrar com ferramentas de monitoramento
* Automatizar validações pós-deploy
* Adicionar stages de testes automatizados
* Integrar com cloud providers (AWS/GCP/Azure)

---

💡 *Documento criado para padronização e melhoria contínua dos processos de infraestrutura e DevOps.*

---

## 👥 Participantes

* **Edmário Santos** — RM565486
* **Kaue Silva de Lima** — RM562071
* **Pedro de Carvalho Gonçalves** — RM561506
* **Gabriel Silva Barbosa** — RM561392
* **Guylherme Ivanildo Migusl** — 521873897
