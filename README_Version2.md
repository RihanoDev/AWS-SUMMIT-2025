# AWS Summit 2025 Summary

This repository contains ### 2. Data Lake & Modern Data Architecture

![Data Lake Movement](images/05-data-lake-movement.jpeg)
![Modern Data Architecture](images/06-modern-data-architecture.jpeg)

```mermaid
graph TD
    subgraph "Data Sources"
        EMR[Amazon EMR]
        RDS2[Amazon RDS]
        DynamoDB2[Amazon DynamoDB]
        SageMaker2[Amazon SageMaker]
        Redshift2[Amazon Redshift]
        OpenSearch2[Amazon OpenSearch]
    end
    
    subgraph "Data Lake Foundation"
        S3_Lake[Amazon S3<br/>Data Lake Storage]
        LakeFormation[AWS Lake Formation<br/>Data Lake Governance]
        Glue[AWS Glue<br/>ETL & Data Catalog]
        Athena[Amazon Athena<br/>Serverless Query]
    end
    
    subgraph "Analytics & ML"
        Redshift_Analytics[Amazon Redshift<br/>Data Warehouse]
        SageMaker_ML[Amazon SageMaker<br/>Machine Learning]
        OpenSearch_Analytics[Amazon OpenSearch<br/>Search Analytics]
    end
    
    EMR --> S3_Lake
    RDS2 --> S3_Lake
    DynamoDB2 --> S3_Lake
    SageMaker2 --> S3_Lake
    Redshift2 --> S3_Lake
    OpenSearch2 --> S3_Lake
    
    S3_Lake --> LakeFormation
    LakeFormation --> Glue
    Glue --> Athena
    
    S3_Lake --> Redshift_Analytics
    S3_Lake --> SageMaker_ML
    S3_Lake --> OpenSearch_Analytics
```

AWS's data lake architecture is built on Lake Formation, Athena, S3, and Glue. These services enable unified data management, automated ETL pipelines, and seamless collaboration across analytics and machine learning workloads. By connecting with EMR, Redshift, SageMaker, DynamoDB, RDS, and OpenSearch Service, organizations can overcome silos, optimize storage, and enforce granular permissions.ages and a comprehensive summary from the AWS Summit 2025, in both English and Bahasa Indonesia.  
All images are located in the `/images` folder and referenced throughout the summary.

---

## English

### 1. Cloud Infrastructure & Observability

![Cloud Architecture](images/01-cloud-infrastructure-architecture.jpeg)

```mermaid
graph TB
    subgraph "AWS Cloud Infrastructure"
        EKS[Amazon EKS<br/>Container Orchestration]
        WAF[AWS WAF<br/>Web Application Firewall]
        OpenSearch[Amazon OpenSearch<br/>Search & Analytics]
        CloudWatch[Amazon CloudWatch<br/>Monitoring & Logging]
        
        subgraph "Compute"
            Graviton[ARM Graviton Processors]
            AMD[AMD Processors]
        end
        
        subgraph "Storage & Streaming"
            MSK[Amazon MSK<br/>Kafka Streaming]
            RDS[Amazon RDS<br/>Relational Database]
            ElastiCache[ElastiCache Redis<br/>In-Memory Cache]
            S3[Amazon S3<br/>Object Storage]
        end
        
        EKS --> Graviton
        EKS --> AMD
        WAF --> EKS
        OpenSearch --> CloudWatch
        MSK --> S3
        RDS --> ElastiCache
    end
```

AWS provides robust, scalable infrastructure for running modern workloads. With services like Amazon EKS supporting ARM Graviton and AMD processors, organizations can deploy containers efficiently and cost-effectively. Security is strengthened through AWS WAF and DDoS Protection, while observability is ensured via Amazon OpenSearch and CloudWatch, enabling real-time monitoring, alerting, and diagnostic analytics. Storage and streaming needs are met with Amazon MSK, RDS, ElastiCache Redis, and S3.

**Use Cases & Benefits:**
- Microservice orchestration using container clusters.
- Lower infrastructure cost with ARM-based compute.
- High availability and rapid recovery for critical apps.
- Real-time metrics, logs, and anomaly detection.

---

### 2. Data Lake & Modern Data Architecture

![Data Lake Movement](images/image5.jpg)
![Modern Data Architecture](images/image6.jpg)

AWS’s data lake architecture is built on Lake Formation, Athena, S3, and Glue. These services enable unified data management, automated ETL pipelines, and seamless collaboration across analytics and machine learning workloads. By connecting with EMR, Redshift, SageMaker, DynamoDB, RDS, and OpenSearch Service, organizations can overcome silos, optimize storage, and enforce granular permissions.

**Use Cases:**
- Centralized data lake for enterprise analytics.
- Automated data cleaning, transformation, and cataloging.
- Secure and scalable sharing of data across departments.

---

### 3. Purpose-Built Databases & Analytics

![Redshift Integration](images/01-cloud-infrastructure-architecture.jpeg)
![Database Types](images/14-database-types.jpeg)

```mermaid
graph LR
    subgraph "AWS Database Portfolio"
        subgraph "Relational"
            RDS3[Amazon RDS<br/>MySQL, PostgreSQL, etc.]
            Aurora[Amazon Aurora<br/>Cloud-Native RDBMS]
        end
        
        subgraph "NoSQL"
            DynamoDB3[Amazon DynamoDB<br/>Key-Value & Document]
            DocumentDB[Amazon DocumentDB<br/>MongoDB Compatible]
            Neptune[Amazon Neptune<br/>Graph Database]
            Timestream[Amazon Timestream<br/>Time-Series]
        end
        
        subgraph "Analytics"
            Redshift3[Amazon Redshift<br/>Data Warehouse]
            ElastiCache2[Amazon ElastiCache<br/>In-Memory]
            QLDB[Amazon QLDB<br/>Ledger Database]
        end
    end
    
    subgraph "Use Cases"
        Gaming[Gaming Leaderboards]
        Retail[Retail Catalogs]
        Social[Social Graphs]
        Financial[Financial Ledgers]
        IoT[IoT Applications]
        Analytics_UC[Business Analytics]
    end
    
    DynamoDB3 --> Gaming
    DynamoDB3 --> IoT
    DocumentDB --> Retail
    Neptune --> Social
    QLDB --> Financial
    Redshift3 --> Analytics_UC
```

AWS offers databases for every workload: relational (Amazon RDS, Aurora), key-value (DynamoDB), document, in-memory, graph, time-series, ledger, and wide column. DynamoDB delivers millisecond performance for web and IoT apps. Redshift provides advanced analytics, federated queries, ML integration, and secure data sharing.

**Use Cases:**
- Real-time gaming leaderboards.
- Retail catalog management.
- Social graphs and fraud detection.
- Financial transaction ledgers.

---

### 4. Data Movement & Integration Patterns

![Outside-In Data Movement](images/04-outside-in-data-movement.jpeg)
![Around-the-Perimeter Movement](images/05-data-lake-movement.jpeg)

```mermaid
flowchart TD
    subgraph "Outside-In Pattern"
        direction TB
        Sources1[Data Sources<br/>EMR, RDS, DynamoDB<br/>SageMaker, Redshift, OpenSearch]
        DataLake1[Centralized Data Lake<br/>Amazon S3]
        Analytics1[Unified Analytics<br/>Cross-service insights]
        
        Sources1 --> DataLake1
        DataLake1 --> Analytics1
    end
    
    subgraph "Around-the-Perimeter Pattern"
        direction LR
        AnalyticsServices[Analytics Services]
        MLServices[ML Services]
        DataServices[Data Services]
        Insights[Deeper Insights<br/>& Intelligence]
        
        AnalyticsServices <--> MLServices
        MLServices <--> DataServices
        DataServices <--> AnalyticsServices
        AnalyticsServices --> Insights
        MLServices --> Insights
        DataServices --> Insights
    end
    
    DataLake1 -.-> AnalyticsServices
    DataLake1 -.-> MLServices
    DataLake1 -.-> DataServices
```

AWS supports flexible data movement patterns:  
- **Outside-In:** Ingest data from sources like EMR, RDS, DynamoDB, SageMaker, Redshift, and OpenSearch into a centralized lake for unified analysis.
- **Around-the-Perimeter:** Circulate data between analytic and ML services for deeper insights and operational intelligence.

**Use Cases:**
- Integrating structured and unstructured data for 360° customer analytics.
- Training ML models with multi-source data.
- Enabling compliance and reporting across business units.

---

### 5. AI/ML & Generative AI Solutions

![AI/ML Stack](images/03-aiml-stack-overview.jpeg)
![Bedrock GenAI Models](images/02-bedrock-genai-models.jpeg)

```mermaid
graph TB
    subgraph "Generative AI Layer"
        Bedrock[Amazon Bedrock<br/>Foundation Models]
        Nova[Amazon Nova<br/>Multi-modal AI]
        
        subgraph "Model Providers"
            Meta[Meta Llama]
            Anthropic[Anthropic Claude]
            Stability[Stability AI]
            Others[Other Providers]
        end
    end
    
    subgraph "ML Platform"
        SageMaker[Amazon SageMaker<br/>End-to-End ML]
        
        subgraph "ML Lifecycle"
            Build[Build Models]
            Train[Train Models]
            Deploy[Deploy Models]
        end
    end
    
    subgraph "AI Services"
        Vision[Amazon Rekognition<br/>Image & Video Analysis]
        Speech[Amazon Transcribe/Polly<br/>Speech Processing]
        Language[Amazon Comprehend<br/>NLP & Translation]
        Chatbot[Amazon Lex<br/>Conversational AI]
    end
    
    subgraph "Applications"
        ChatbotApp[Chatbots & Assistants]
        ContentGen[Content Generation]
        Predictive[Predictive Analytics]
        Automation[Process Automation]
    end
    
    Bedrock --> Meta
    Bedrock --> Anthropic
    Bedrock --> Stability
    Bedrock --> Others
    Nova --> Bedrock
    
    SageMaker --> Build
    SageMaker --> Train
    SageMaker --> Deploy
    
    Vision --> ChatbotApp
    Speech --> ChatbotApp
    Language --> ContentGen
    Chatbot --> Automation
    
    Bedrock --> ChatbotApp
    SageMaker --> Predictive
```

AWS Bedrock and Nova Foundation Models offer managed generative AI from top providers (Meta, Anthropic, Stability.ai, etc.), supporting text, vision, code, and video generation. SageMaker accelerates ML lifecycle, from building to deployment. The AI/ML stack includes easy-to-use APIs for vision (Rekognition), speech (Transcribe, Polly), translation, and natural language understanding (Comprehend, Lex).

**Use Cases:**
- Deploying chatbots and intelligent assistants.
- Automated content generation for marketing.
- AI-powered predictive analytics in healthcare.

---

### 6. Security & Compliance

![Security Solutions Overview](images/12-security-solutions-overview.jpeg)
![Secure by Design (Graviton4)](images/11-secure-by-design-graviton4.jpeg)

```mermaid
graph TB
    subgraph "Security Layers"
        subgraph "Silicon Level"
            Graviton4[AWS Graviton4<br/>Secure by Design]
        end
        
        subgraph "Identity & Access"
            IAM[AWS IAM<br/>Identity Management]
            Organizations[AWS Organizations<br/>Account Management]
            Cognito[Amazon Cognito<br/>User Authentication]
            Directory[AWS Directory Service<br/>Active Directory]
        end
        
        subgraph "Data Protection"
            Macie[Amazon Macie<br/>Data Discovery & Classification]
            KMS[AWS KMS<br/>Key Management]
            CloudHSM[AWS CloudHSM<br/>Hardware Security]
            Secrets[AWS Secrets Manager<br/>Secrets Management]
            Certificate[AWS Certificate Manager<br/>SSL/TLS Certificates]
        end
        
        subgraph "Network Protection"
            Firewall[AWS Firewall Manager<br/>Centralized Firewall]
            WAF2[AWS WAF<br/>Web Application Firewall]
            VPC[Amazon VPC<br/>Network Isolation]
        end
        
        subgraph "Threat Detection & Response"
            SecurityHub[AWS Security Hub<br/>Security Posture]
            GuardDuty[Amazon GuardDuty<br/>Threat Detection]
            SecurityLake[Amazon Security Lake<br/>Security Data Lake]
            Inspector[Amazon Inspector<br/>Vulnerability Assessment]
            Detective[Amazon Detective<br/>Security Investigation]
            CloudWatch2[Amazon CloudWatch<br/>Monitoring]
            Config[AWS Config<br/>Configuration Compliance]
            CloudTrail[AWS CloudTrail<br/>API Auditing]
        end
    end
    
    subgraph "Use Cases"
        Finance[Financial Compliance]
        Healthcare[Healthcare Regulations]
        ThreatResponse[Automated Threat Response]
        Encryption[End-to-End Encryption]
    end
    
    Graviton4 --> IAM
    IAM --> Macie
    Macie --> KMS
    KMS --> CloudHSM
    
    Firewall --> WAF2
    WAF2 --> VPC
    
    SecurityHub --> GuardDuty
    GuardDuty --> SecurityLake
    Inspector --> Detective
    
    SecurityHub --> Finance
    Macie --> Healthcare
    GuardDuty --> ThreatResponse
    KMS --> Encryption
```

Security is built into every layer of AWS—from silicon (Graviton4 processors) to services:
- **Identity & Access Management:** IAM, Organizations, Cognito, Directory Service.
- **Data Protection:** Macie, KMS, CloudHSM, Secrets Manager, Certificate Manager.
- **Network Protection:** Firewall Manager, WAF, VPC.
- **Threat Detection & Response:** Security Hub, GuardDuty, Security Lake, Inspector, Detective, CloudWatch, Config, CloudTrail.

**Use Cases:**
- Regulatory compliance for finance and healthcare.
- Automated threat detection and incident response.
- End-to-end encryption for sensitive data.

---

### 7. DevSecOps & Vulnerability Management

![Vulnerability Scanning Workflow](images/08-vulnerability-scanning-workflow.jpeg)
![Automated Image Build & Scan](images/09-automated-image-build-scan.jpeg)
![CI/CD Pipeline Security](images/10-cicd-pipeline-security.jpeg)

```mermaid
flowchart LR
    subgraph "Development Lifecycle Security"
        subgraph "Source Code Phase"
            SourceCode[Source Code Repository]
            SourceScan[Source Code Scan<br/>SAST Analysis]
        end
        
        subgraph "Build Phase"
            ImageBuild[Container Image Build]
            ImageScan[Container Image Scan<br/>Vulnerability Detection]
            ImageBuilder[EC2 Image Builder<br/>Automated Builds]
        end
        
        subgraph "Deploy Phase"
            CodePipeline[AWS CodePipeline<br/>CI/CD Orchestration]
            TrustedImages[Trusted Image Registry]
            K8sDeploy[Kubernetes Deployment]
        end
        
        subgraph "Runtime Phase"
            RuntimeScan[Runtime Security Monitoring]
            Inspector2[Amazon Inspector<br/>Continuous Assessment]
            Monitoring[Security Monitoring]
        end
    end
    
    SourceCode --> SourceScan
    SourceScan --> ImageBuild
    ImageBuild --> ImageScan
    ImageScan --> ImageBuilder
    ImageBuilder --> CodePipeline
    CodePipeline --> TrustedImages
    TrustedImages --> K8sDeploy
    K8sDeploy --> RuntimeScan
    RuntimeScan --> Inspector2
    Inspector2 --> Monitoring
    
    ImageScan -.->|Fail| ImageBuild
    CodePipeline -.->|Security Gate| TrustedImages
```

Security is automated across development workflows:
- **Source Code Scan:** Identifies vulnerabilities before deployment.
- **Image Scan:** Scans container images prior to running on Kubernetes clusters.
- **Runtime Scan:** Monitors workloads post deployment.
- **EC2 Image Builder & Amazon Inspector:** Orchestrate builds and scan images automatically.
- **CodePipeline Integration:** Ensures only trusted images are deployed.

**Use Cases:**
- Securing microservices in CI/CD pipelines.
- Continuous compliance checks for cloud-native apps.
- Rapid vulnerability remediation.

---

### 8. Generative AI Security

![GenAI Security Use Cases](images/13-genai-security-use-cases.jpeg)
![Defense-in-Depth for GenAI](images/14-database-types.jpeg)

```mermaid
graph TB
    subgraph "Generative AI Security Framework"
        subgraph "Security OF GenAI"
            direction TB
            GenAIApps[GenAI Applications]
            NewThreats[New Threat Vectors]
            ProtectionMechanisms[Protection Mechanisms]
            
            GenAIApps --> NewThreats
            NewThreats --> ProtectionMechanisms
        end
        
        subgraph "GenAI FOR Security"
            direction TB
            SecurityOps[Security Operations]
            AIDetection[AI-Powered Detection]
            AutomatedResponse[Automated Response]
            
            SecurityOps --> AIDetection
            AIDetection --> AutomatedResponse
        end
    end
    
    subgraph "Defense-in-Depth Layers"
        Layer1[Policies & User Awareness]
        Layer2[Network & Edge Protection]
        Layer3[Identity & Access Management]
        Layer4[Threat Detection & Response]
        Layer5[Infrastructure & Application Security]
        
        Layer1 --> Layer2
        Layer2 --> Layer3
        Layer3 --> Layer4
        Layer4 --> Layer5
    end
    
    subgraph "Implementation"
        SecureChatbots[Secure AI Chatbots]
        AutoVulnScan[Automated Vulnerability Scanning]
        ComplianceAI[AI Compliance Monitoring]
    end
    
    ProtectionMechanisms --> Layer1
    AutomatedResponse --> Layer4
    
    Layer5 --> SecureChatbots
    AIDetection --> AutoVulnScan
    Layer3 --> ComplianceAI
```

AWS addresses two critical Generative AI security areas:
- **Security of Generative AI:** Protecting applications leveraging GenAI against new threats.
- **GenAI for Security:** Using AI to proactively detect and mitigate vulnerabilities.

Layered defense strategies include:
- Policies and user awareness.
- Network and edge protection.
- Identity management and access controls.
- Threat detection and incident response.
- Infrastructure and application safeguards.

**Use Cases:**
- Secure deployment of AI-powered chatbots.
- Automated vulnerability scanning using GenAI.
- Regulatory compliance for AI services.

---

### 9. Training & Best Practices

![Classroom Training Links](images/07-classroom-training-links.jpeg)

```mermaid
mindmap
  root((AWS Training))
    Data Lake
      Building Data Lakes
      Data Cataloging
      Lake Formation Setup
      Data Governance
    Analytics
      Batch Processing
      Streaming Analytics
      Amazon Redshift
      Advanced Analytics
    Machine Learning
      SageMaker Platform
      Model Training
      Model Deployment
      MLOps Best Practices
    Database Design
      Purpose-Built Databases
      Scalability Planning
      Performance Optimization
      Migration Strategies
    Security
      Secure Architectures
      Compliance Frameworks
      Identity Management
      Threat Detection
```

AWS offers comprehensive training resources for:
- Building data lakes, batch and streaming analytics.
- Using Amazon Redshift and SageMaker for advanced analytics.
- Planning and designing scalable databases.
- Implementing security best practices.

**Use Cases:**
- Upskilling developers and data engineers.
- Accelerating enterprise cloud adoption.
- Implementing best practices for secure architectures.

---

# Conclusion

AWS empowers organizations with a unified platform for cloud infrastructure, modern data architecture, analytics, AI/ML, and multilayered security. Seamless integration, automated workflows, and extensive training resources enable innovation, operational excellence, and robust security for enterprises of any scale.

---

## Bahasa Indonesia

### 1. Infrastruktur Cloud & Observabilitas

![Cloud Architecture](images/01-cloud-infrastructure-architecture.jpeg)

AWS menyediakan infrastruktur cloud yang kuat dan skalabel untuk menjalankan berbagai aplikasi modern. Dengan dukungan Amazon EKS pada ARM Graviton dan prosesor AMD, perusahaan dapat mengelola container dengan efisien dan hemat biaya. Keamanan diperkuat lewat AWS WAF dan perlindungan DDoS, sementara observabilitas dijaga menggunakan Amazon OpenSearch dan CloudWatch yang memungkinkan monitoring real-time dan analitik diagnostik. Penyimpanan dan streaming data didukung Amazon MSK, RDS, ElastiCache Redis, dan S3.

**Use Case & Manfaat:**  
- Orkestrasi microservice dengan cluster container.  
- Efisiensi biaya infrastruktur dengan ARM compute.  
- Ketersediaan tinggi dan recovery cepat untuk aplikasi kritikal.  
- Pemantauan metrik dan log secara real-time.

---

### 2. Data Lake & Arsitektur Data Modern

![Data Lake Movement](images/05-data-lake-movement.jpeg)
![Modern Data Architecture](images/06-modern-data-architecture.jpeg)

Arsitektur data lake AWS didukung oleh Lake Formation, Athena, S3, dan Glue. Layanan ini memungkinkan manajemen data terpusat, pipeline ETL otomatis, serta kolaborasi analitik dan machine learning secara seamless. Integrasi dengan EMR, Redshift, SageMaker, DynamoDB, RDS, dan OpenSearch Service membantu mengatasi silo data, optimasi penyimpanan, dan kontrol akses granular.

**Use Case:**  
- Data lake terpusat untuk analitik perusahaan.  
- Otomasi pembersihan, transformasi, dan katalog data.  
- Berbagi data secara aman dan skalabel antar tim.

---

### 3. Database & Analitik Purpose-Built

![Redshift Integration](images/01-cloud-infrastructure-architecture.jpeg)
![Database Types](images/14-database-types.jpeg)

AWS menawarkan berbagai pilihan database untuk setiap kebutuhan: relasional (Amazon RDS, Aurora), key-value (DynamoDB), dokumen, in-memory, graph, time-series, ledger, dan wide column. DynamoDB memberikan performa milidetik untuk aplikasi web dan IoT. Redshift mendukung analitik lanjut, federated query, integrasi ML, serta data sharing yang aman.

**Use Case:**  
- Leaderboard real-time untuk gaming.  
- Manajemen katalog retail.  
- Analisis graph sosial dan deteksi fraud.  
- Ledger transaksi keuangan.

---

### 4. Pola Pergerakan & Integrasi Data

![Outside-In Data Movement](images/04-outside-in-data-movement.jpeg)
![Around-the-Perimeter Movement](images/05-data-lake-movement.jpeg)

AWS mendukung pola pergerakan data yang fleksibel:  
- **Outside-In:** Ingest data dari EMR, RDS, DynamoDB, SageMaker, Redshift, dan OpenSearch ke data lake terpusat untuk analitik terpadu.
- **Around-the-Perimeter:** Sirkulasi data antar layanan analitik dan ML untuk insight lebih mendalam.

**Use Case:**  
- Integrasi data terstruktur dan tidak terstruktur untuk analitik pelanggan.  
- Pelatihan model ML dengan data multisumber.  
- Mendukung compliance dan reporting lintas divisi.

---

### 5. Solusi AI/ML & Generative AI

![AI/ML Stack](images/03-aiml-stack-overview.jpeg)
![Bedrock GenAI Models](images/02-bedrock-genai-models.jpeg)

AWS Bedrock dan Nova Foundation Models menawarkan generative AI managed dari berbagai provider (Meta, Anthropic, Stability.ai, dll), mendukung generasi teks, gambar, kode, dan video. SageMaker mempercepat siklus ML, dari pembangunan hingga deployment. Stack AI/ML mencakup API mudah untuk vision, speech, translation, dan pemahaman bahasa alami.

**Use Case:**  
- Deploy chatbot dan asisten cerdas.  
- Otomatisasi konten pemasaran.  
- Prediksi berbasis AI di bidang kesehatan.

---

### 6. Security & Compliance

![Security Solutions Overview](images/12-security-solutions-overview.jpeg)
![Secure by Design (Graviton4)](images/11-secure-by-design-graviton4.jpeg)

Keamanan AWS ada di setiap lapisan, mulai dari hardware (Graviton4) hingga layanan cloud:
- **Identity & Access Management:** IAM, Organizations, Cognito, Directory Service.
- **Data Protection:** Macie, KMS, CloudHSM, Secrets Manager, Certificate Manager.
- **Network Protection:** Firewall Manager, WAF, VPC.
- **Threat Detection & Response:** Security Hub, GuardDuty, Security Lake, Inspector, Detective, CloudWatch, Config, CloudTrail.

**Use Case:**  
- Compliance regulasi untuk sektor finansial dan kesehatan.  
- Deteksi dan respon ancaman otomatis.  
- Enkripsi end-to-end untuk data sensitif.

---

### 7. DevSecOps & Manajemen Kerentanan

![Vulnerability Scanning Workflow](images/08-vulnerability-scanning-workflow.jpeg)
![Automated Image Build & Scan](images/09-automated-image-build-scan.jpeg)
![CI/CD Pipeline Security](images/10-cicd-pipeline-security.jpeg)

Keamanan otomatis di seluruh workflow development:
- **Source Code Scan:** Deteksi kerentanan sebelum deployment.
- **Image Scan:** Pemindaian image container sebelum berjalan di cluster Kubernetes.
- **Runtime Scan:** Monitoring workload setelah deployment.
- **EC2 Image Builder & Amazon Inspector:** Orkestrasi build dan scanning image otomatis.
- **Integrasi CodePipeline:** Menjamin hanya image terpercaya yang di-deploy.

**Use Case:**  
- Mengamankan microservices di pipeline CI/CD.
- Compliance otomatis untuk aplikasi cloud-native.
- Remediasi kerentanan secara cepat.

---

### 8. Keamanan Generative AI

![GenAI Security Use Cases](images/13-genai-security-use-cases.jpeg)
![Defense-in-Depth for GenAI](images/14-database-types.jpeg)

AWS fokus pada dua area keamanan Generative AI:
- **Keamanan Generative AI:** Melindungi aplikasi berbasis GenAI dari ancaman baru.
- **GenAI untuk Keamanan:** Menggunakan AI untuk mendeteksi dan mengurangi kerentanan secara proaktif.

Strategi defense-in-depth meliputi:
- Kebijakan dan awareness.
- Proteksi jaringan dan edge.
- Manajemen identitas dan akses.
- Deteksi ancaman dan respons insiden.
- Perlindungan infrastruktur dan aplikasi.

**Use Case:**  
- Deploy chatbot AI yang aman.  
- Scanning kerentanan otomatis dengan GenAI.  
- Kepatuhan regulasi untuk layanan AI.

---

### 9. Training & Best Practices

![Classroom Training Links](images/07-classroom-training-links.jpeg)

AWS menyediakan pelatihan komprehensif untuk:
- Membangun data lake, analitik batch & streaming.
- Menggunakan Amazon Redshift dan SageMaker untuk analitik tingkat lanjut.
- Perencanaan dan desain database yang skalabel.

**Use Case:**  
- Pengembangan skill developer dan data engineer.
- Mempercepat adopsi cloud di perusahaan.
- Implementasi best practice arsitektur aman dan skalabel.

---

# Kesimpulan

AWS memberdayakan organisasi dengan platform terpadu untuk infrastruktur cloud, arsitektur data modern, analitik, AI/ML, dan keamanan berlapis. Integrasi seamless, workflow otomatis, dan resource pelatihan mendukung inovasi, efisiensi operasional, dan keamanan bagi enterprise di berbagai skala.
