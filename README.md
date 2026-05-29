# Repositório Nota 10: Roteiro de Aprendizado em Cibersegurança do Zero

## 1. Contexto e Objetivos
O cenário atual de ameaças digitais exige profissionais que compreendam a segurança da informação desde a base técnica até a análise prática de vulnerabilidades. Este caderno temático serve como um mapa de estudos estruturado para quem está iniciando na área de Cibersegurança do absoluto zero. O objetivo é estabelecer uma base sólida em redes de computadores, sistemas operacionais (Linux) e mentalidade defensiva antes de avançar para ferramentas complexas de teste de intrusão.

### Objetivos de Estudo:
* Dominar os fundamentos do modelo TCP/IP e o funcionamento dos principais protocolos de rede (HTTP, HTTPS, SSH, DNS).
* Compreender a administração básica de sistemas Linux, com foco na manipulação de permissões de arquivos e uso do terminal de comandos.
* Fixar e aplicar os três pilares da Segurança da Informação (Tríade CID: Confidencialidade, Integridade e Disponibilidade).

---

## 2. Curadoria de Fontes
As referências abaixo foram selecionadas por sua qualidade didática, autoridade técnica e relevância no mercado, sendo ideais para alimentar a base de conhecimento do NotebookLM:

1. **CISA (Cybersecurity and Infrastructure Security Agency) - Cyber Essentials Guidelines**
   * *O que aborda:* Guia governamental norte-americano que detalha as práticas básicas indispensáveis para a proteção de sistemas, controle de acessos e segurança de redes corporativas.
2. **OWASP Top 10 (Open Web Application Security Project) - Relatório Oficial**
   * *O que aborda:* Relatório padrão global sobre as 10 vulnerabilidades de segurança mais críticas em aplicações web, essencial para entender os alvos mais comuns de ataques.
3. **Linux Command Line and Shell Scripting Bible (Richard Blum) - Capítulos 1 a 5**
   * *O que aborda:* Documentação de referência para o entendimento do ecossistema Linux, navegação por diretórios e controle de privilégios via linha de comando.

---

## 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

### Primeira Tentativa (Prompt Superficial - Erro)
* **O que foi perguntado**: "Como virar hacker do zero?"
* **Resposta obtida**: Uma resposta genérica e puramente teórica sobre ética na internet, sem caminhos práticos, cronogramas ou tópicos de estudo reais.
* **Cicatriz/Lição Aprendida**: Termos informais geram respostas vagas. Na cibersegurança, é preciso usar a terminologia correta do mercado (como "Segurança Ofensiva", "Pentest" ou "Defesa de Perímetro") e delimitar o escopo técnico para obter guias úteis da IA.

### Versão Refinada (Prompt de Maturidade Técnica - Sucesso)
* **O que foi perguntado**: "Atue como um Especialista em Segurança da Informação (Red Team). Com base no relatório OWASP Top 10 fornecido nas fontes, explique o conceito de 'Injeção de SQL' (SQLi) utilizando uma analogia simples do mundo real e demonstre como um desenvolvedor de software pode mitigar esse risco usando queries preparadas."
* **Resultado obtido**: Uma explicação cirúrgica, mostrando que a injeção ocorre quando dados enviados pelo usuário são confundidos com instruções do sistema, e que a solução definitiva envolve separar estritamente o código de execução dos dados recebidos através de parametrização.

---

## 4. Miniguia de Estudo (Entrega Final)

### Resumo Estruturado do Assunto
A jornada em cibersegurança não começa quebrando sistemas, mas sim entendendo profundamente como eles funcionam em condições normais. A segurança robusta é construída através do conceito de Defesa em Camadas (Defense in Depth):

* **Segurança de Redes**: Todo o tráfego digital passa por portas lógicas (ex: porta 80 para HTTP padrão, porta 443 para HTTPS criptografado e porta 22 para conexões seguras via SSH). Compreender o "Handshake TCP" é o primeiro passo para analisar tráfegos suspeitos.
* **A Tríade CID**:
  * **Confidencialidade**: Garantir que apenas pessoas estritamente autorizadas tenham acesso ao dado (ex: uso de criptografia forte em repouso e em trânsito).
  * **Integridade**: Garantir que a informação não foi alterada ou corrompida durante o caminho (ex: validação através de funções de hash matemático como SHA-256).
  * **Disponibilidade**: Garantir que o sistema e os dados permaneçam online e acessíveis quando solicitados por usuários legítimos (ex: implementação de firewalls contra ataques de negação de serviço - DoS/DDoS).

### Glossário de Conceitos-Chave
* **Pentest (Teste de Intrusão)**: Ataque simulado, controlado e totalmente autorizado contra um sistema ou rede para encontrar e relatar vulnerabilidades antes que um cibercriminoso real as explore.
* **Phishing**: Técnica maliciosa de engenharia social que utiliza e-mails, sites ou mensagens falsas, imitando instituições confiáveis, para enganar pessoas e roubar credenciais ou dados financeiros.
* **Firewall**: Dispositivo de segurança (hardware ou software) que monitora, analisa e filtra todo o tráfego que entra e sai de uma rede com base em um conjunto de regras de segurança predefinidas.
* **Malware**: Termo geral que define qualquer "software malicioso" projetado especificamente para infiltrar-se, danificar ou roubar informações de um dispositivo (inclui vírus, ransomwares, trojans e spywares).

### Toolkit de Prompts Reutilizáveis para Revisão
* **Para Criar Laboratórios Práticos**: "Crie um roteiro detalhado de laboratório prático, seguro e isolado usando máquinas virtuais (como VirtualBox) para que eu possa praticar comandos básicos de varredura de rede utilizando o terminal Linux."
* **Para Simulação de Incidentes**: "Atue como um analista de segurança sênior (Blue Team). Apresente um cenário fictício de suspeita de vazamento de dados em uma empresa de tecnologia e me faça perguntas passo a passo para que eu tome as decisões de contenção da ameaça."
