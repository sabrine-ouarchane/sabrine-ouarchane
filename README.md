<div align="center">

# IA et cybersécurité : construire des systèmes intelligents, et les sécuriser

<a href="https://sabrine-ouarchane.github.io">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=4A90E2&center=true&vCenter=true&width=700&lines=%C3%89l%C3%A8ve+ing%C3%A9nieure+IA+%26+Cybers%C3%A9curit%C3%A9;ENSA+B%C3%A9ni+Mellal;S%C3%A9curit%C3%A9+des+syst%C3%A8mes+IA;Vision+par+ordinateur+%7C+Blockchain+%7C+Forensique;En+recherche+de+stage+PFE+%E2%80%93+janvier+2027" alt="Présentation animée" />
</a>

<p>
  <a href="https://sabrine-ouarchane.github.io"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/sabrine-ouarchane-3096a8333"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:sabrineouarchane56@gmail.com"><img src="https://img.shields.io/badge/E--mail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"/></a>
</p>

</div>

---

## 👩‍💻 À propos

Je suis Sabrine, élève ingénieure à l'**ENSA Béni Mellal**. Je m'intéresse à ce qui se passe à la frontière entre les deux.

> 🔎 **Je cherche un stage de PFE en cybersécurité à partir de janvier 2027.** N'hésitez pas à me contacter !

---

## 🚀 Mes projets

### 🛡️ [Surveillance HSE par vision artificielle, sécurisée de bout en bout](https://github.com/sabrine-ouarchane/hse-vision-securisee)
*Projet de stage PFA, Groupe OCP*

Détection des EPI, des comportements à risque et des situations homme-machine avec YOLOv8, zonage dynamique des risques à partir des capteurs et tableau de bord d'alertes. Sécurité intégrée : détection du sabotage caméra, contrôle de plausibilité des capteurs, authentification scrypt et RBAC, journal d'audit chaîné SHA-256 et signé HMAC, contrôle d'intégrité du modèle et évaluation de la robustesse face aux attaques adverses (FGSM, PGD, patch). **240 tests automatisés.**

![YOLOv8](https://img.shields.io/badge/YOLOv8-00B3A4?style=flat-square) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Attaques adverses](https://img.shields.io/badge/Robustesse_adverse-FGSM_%7C_PGD-C8102E?style=flat-square)

### 🎯 [AD-Hunter : détection en temps réel des attaques Active Directory](https://github.com/sabrine-ouarchane/ad-hunter)
*Projet Big Data en binôme, ENSA Béni Mellal*

Les journaux Windows transitent par Apache Kafka (KRaft, partitionné par machine) et sont analysés par Spark Structured Streaming avec des règles alignées sur MITRE ATT&CK : règles par événement en une seule passe, fenêtres de 5 minutes avec watermark (password spraying, Kerberoasting) et jointure entre deux flux. Une corrélation par union-find regroupe les alertes en incidents, dessinés en direct sur le plan d'une entreprise simulée de 300 employés, du poste compromis jusqu'au DCSync. Évalué sur des attaques réelles (OTRF, Splunk) : **17 étapes d'attaque sur 17 détectées, 0 fausse alerte, 31 alertes regroupées en 3 incidents, 1 716 événements/s.**

![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![Spark](https://img.shields.io/badge/Spark_Structured_Streaming-E25A1C?style=flat-square&logo=apachespark&logoColor=white) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-C8102E?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

### ⛓️ [CrowdFund DAO : crowdfunding décentralisé et sécurisé](https://github.com/sabrine-ouarchane/crowdfund-dao)

Smart contracts Solidity (jeton ERC-20, gouvernance DAO avec snapshot et timelock, multisig 2-sur-3), dApp React et IPFS, **46 tests dont fuzzing**, audit Slither, déploiement sur Sepolia et détection de fraude en Python.

![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![IPFS](https://img.shields.io/badge/IPFS-65C2CB?style=flat-square&logo=ipfs&logoColor=white) ![Slither](https://img.shields.io/badge/Audit-Slither-orange?style=flat-square)

### 🌐 [Lab pfSense : segmentation LAN/DMZ et portail captif](https://github.com/sabrine-ouarchane/pfsense-captive-portal-dmz-lab)

Pare-feu, règles de filtrage, NAT et authentification par portail captif sous VirtualBox.

![pfSense](https://img.shields.io/badge/pfSense-212121?style=flat-square&logo=pfsense&logoColor=white) ![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=flat-square&logo=virtualbox&logoColor=white)

### 🔐 [Assistant IA responsable et conforme au RGPD](https://github.com/sabrine-ouarchane/assistant-ia-responsable-rgpd)

Application web (Flask) avec filtre de données personnelles, historique, mode dégradé et supervision humaine, conçue pour respecter le RGPD.

![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![RGPD](https://img.shields.io/badge/Conformit%C3%A9-RGPD-003399?style=flat-square)

### 🏫 [Smart Campus Edge GenAI](https://github.com/sabrine-ouarchane/smart-campus-edge-genai)

Assistant IA générative à architecture Edge/Cloud, avec détection du stress, filtre RGPD et mode dégradé.

![GenAI](https://img.shields.io/badge/IA_g%C3%A9n%C3%A9rative-412991?style=flat-square) ![Edge](https://img.shields.io/badge/Edge%2FCloud-555555?style=flat-square)

### 🧪 [Linux Forensics Lab](https://github.com/sabrine-ouarchane/linux-forensics-lab)

Simulation d'attaque (Cyber Kill Chain), durcissement, journalisation auditd, analyse forensique et réponse à incident sur un serveur Ubuntu.

![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white) ![auditd](https://img.shields.io/badge/auditd-2E3440?style=flat-square)

### 🔍 [Audit de sécurité d'un système Linux](https://github.com/sabrine-ouarchane/audit-securite-linux)

Audit manuel et automatisé d'un serveur Ubuntu 24.04 selon l'ANSSI, la DGSSI et le CIS : script d'audit (68 contrôles), Lynis, OpenSCAP et OpenVAS, rejeu d'attaques (nmap, Hydra, élévation de privilèges), durcissement sûr et réversible, et tableau de bord de consolidation. **Conformité ANSSI passée de 41 % à 90 %.**

![Lynis](https://img.shields.io/badge/Lynis-2E3440?style=flat-square) ![OpenSCAP](https://img.shields.io/badge/OpenSCAP-004088?style=flat-square) ![OpenVAS](https://img.shields.io/badge/OpenVAS-66C430?style=flat-square) ![Hydra](https://img.shields.io/badge/Hydra-C8102E?style=flat-square) ![ANSSI](https://img.shields.io/badge/ANSSI-003399?style=flat-square) ![DGSSI](https://img.shields.io/badge/DGSSI-006233?style=flat-square)

### 🤖 [RAG sécurisé pour la Cyber Threat Intelligence](https://github.com/sabrine-ouarchane/secure-cti-rag)

Assistant RAG interrogeant les CVE et le référentiel MITRE ATT&CK, qui cite ses sources et valide leur provenance, testé contre des documents trompeurs ou malveillants.

![RAG](https://img.shields.io/badge/RAG-412991?style=flat-square) ![Embeddings](https://img.shields.io/badge/Embeddings-5A4FCF?style=flat-square) ![CVE](https://img.shields.io/badge/CVE-C8102E?style=flat-square) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-C8102E?style=flat-square) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

---

## 🛠️ Compétences

<div align="center">

<img src="https://skillicons.dev/icons?i=python,java,flask,react,solidity,linux,ubuntu,docker,git&theme=dark" alt="Langages et outils"/>

<br/><br/>

<img src="https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white"/>
<img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white"/>
<img src="https://img.shields.io/badge/nmap-4682B4?style=flat-square"/>
<img src="https://img.shields.io/badge/OpenVAS-66C430?style=flat-square"/>
<img src="https://img.shields.io/badge/Lynis-2E3440?style=flat-square"/>
<img src="https://img.shields.io/badge/MITRE_ATT%26CK-C8102E?style=flat-square"/>
<img src="https://img.shields.io/badge/YOLOv8-00B3A4?style=flat-square"/>
<img src="https://img.shields.io/badge/LLM_%26_RAG-412991?style=flat-square"/>
<img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white"/>
<img src="https://img.shields.io/badge/Spark_Streaming-E25A1C?style=flat-square&logo=apachespark&logoColor=white"/>

</div>

---

## 📊 Activité GitHub

<div align="center">

<img src="https://streak-stats.demolab.com?user=sabrine-ouarchane&theme=tokyonight&hide_border=true&locale=fr" alt="Série de contributions"/>

</div>

---

## 📫 Me contacter

- 🌐 Portfolio : [sabrine-ouarchane.github.io](https://sabrine-ouarchane.github.io)
- 💼 LinkedIn : [Sabrine Ouarchane](https://www.linkedin.com/in/sabrine-ouarchane-3096a8333)
- ✉️ E-mail : [sabrineouarchane56@gmail.com](mailto:sabrineouarchane56@gmail.com)
