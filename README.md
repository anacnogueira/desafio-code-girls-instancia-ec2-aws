# Arquitetura do Projeto - AWS (EC2, EBS e RDS)

## 📌 Visão Geral

Este projeto representa uma arquitetura em nuvem utilizando **Amazon Web Services (AWS)**, onde um ator (usuário ou sistema externo) envia arquivos para serem processados e armazenados em uma instância **EC2** que se comunica com volumes **EBS** e um banco de dados **RDS**.

O objetivo é garantir processamento, armazenamento e persistência de dados de forma escalável e segura.

---

## 🏗️ Componentes da Arquitetura

### 👤 Actor

- Representa o usuário ou sistema que envia arquivos para processamento.
- Interage diretamente com a aplicação hospedada na instância **EC2**.

### 🖥️ EC2 (Elastic Compute Cloud)

- Servidor virtual responsável por executar a aplicação.
- Recebe arquivos enviados pelo usuário e processa as informações.
- Faz a comunicação tanto com os volumes EBS quanto com o banco de dados RDS.

### 💾 EBS (Elastic Block Store)

- **D - EBS**: Volume utilizado para **armazenamento inicial** dos arquivos enviados.
- **E - EBS**: Volume utilizado para **armazenamento processado ou final**.
- Garantem persistência de dados vinculados à instância EC2.

### 🗄️ RDS (Relational Database Service)

- Banco de dados relacional gerenciado pela AWS.
- Armazena informações estruturadas, como metadados dos arquivos, logs de processamento ou dados transacionais.
- Proporciona alta disponibilidade, backup automatizado e escalabilidade.

---

## 🔄 Fluxo de Operações

1. O **usuário** envia um arquivo para a aplicação.
2. O arquivo é recebido pela instância **EC2**.
3. O arquivo pode ser salvo no volume **D - EBS**.
4. A aplicação processa o arquivo:
   - Metadados são registrados no **RDS**.
   - Arquivos processados são movidos para o volume **E - EBS**.
5. O usuário pode consultar os resultados ou processamentos armazenados.

---

## ✅ Benefícios da Arquitetura

- **Escalabilidade**: EC2 pode ser ajustado para lidar com diferentes cargas de trabalho.
- **Segurança**: EBS e RDS oferecem criptografia e backups automáticos.
- **Separação de responsabilidades**: Armazenamento dividido entre volumes distintos para melhor organização.
- **Alta disponibilidade**: Uso de RDS garante resiliência e confiabilidade dos dados.

---

## 🚀 Possíveis Melhorias Futuras

- Implementar **Load Balancer (ELB)** para distribuir requisições em múltiplas EC2.
- Utilizar **S3** para armazenamento de arquivos ao invés de EBS, visando maior durabilidade e escalabilidade.
- Aplicar **CloudWatch** para monitoramento da infraestrutura.
- Adicionar **Auto Scaling** para adequar a capacidade do EC2 automaticamente.

---

## 📖 Conclusão

Este projeto demonstra um fluxo simples e robusto de processamento de arquivos em nuvem utilizando a AWS, integrando EC2, EBS e RDS para fornecer uma solução eficiente e escalável.
