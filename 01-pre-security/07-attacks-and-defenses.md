# Module 7: Attacks and Defenses

**Status do Módulo:** Concluido ✅

**Período:** -

[← Voltar ao README](../README.md)

c

## Salas

| Sala | Data |
|---|---|
| The CIA Triad | ⌚ A Concluir  |
| Cryptography Concepts | ⌚ A Concluir  |
| Become a Hacker | ⌚ A Concluir  |
| Become a Defender | ⌚ A Concluir |
---

# The CIA Triad ✅

**Data:** 14/12/2026

**O que aprendi:**
- Compreendi os três pilares fundamentais da segurança da informação (**CIA Triad**):
  - **Confidentiality (Confidencialidade):** Garante que dados sensíveis só sejam acessados por pessoas autorizadas (ex.: controle de acesso, criptografia).
  - **Integrity (Integridade):** Garante que os dados não sejam modificados sem autorização, mantendo sua confiabilidade.
  - **Availability (Disponibilidade):** Garante que dados e serviços estejam acessíveis aos usuários autorizados sempre que necessários (ex.: proteção contra DDoS e redundância).
- Entendi que a segurança não se resume a ferramentas ou bloqueios, mas sim à manutenção dessas três condições para os dados digitais.
- Associei cada pilar a situações do mundo real e digital (ex.: credenciais em post-its quebram a confidencialidade; alteração de notas/transferências quebra a integridade; queda de site ou falta de energia quebra a disponibilidade).
- Aprendi a aplicar a **Security Mindset**: analisar incidentes perguntando o que foi afetado (dados expostos? modificados sem permissão? sistemas indisponíveis?).
- Pratiquei na atividade interativa (Hands-on Scenario), classificando 9 incidentes de segurança de acordo com o pilar da CIA mais afetado.

**Dificuldade:** Não tive dificuldades. A sala foi satisfatória e com um conteúdo muito bom — inclusive já dominava essa base por conta da faculdade, o que facilitou bastante o ritmo.

**Lição-chave:** A Tríade CIA é a base de tudo na cibersegurança. Seja defendendo ou atacando, todo incidente gira em torno de tentar manter (ou comprometer) a Confidencialidade, a Integridade e a Disponibilidade da informação.

![Print da Sala](../images/the-cia-triad-complete.jpg)
---

# Cryptography Concepts ✅

**Data:** 27/12/2026

**O que aprendi:**
- Compreendi os conceitos básicos de criptografia: **Plaintext** (mensagem legível), **Ciphertext** (mensagem embaralhada), **Key** (segredo que controla o embaralhamento) e **Algorithm** (receita pública que define como usar a chave). A segurança vem de manter a chave em segredo, não o algoritmo.
- Entendi na prática como funciona a **Cifra de César**: um deslocamento fixo no alfabeto (ex.: chave 3 transforma `HELLO` em `KHOOR`) e como descriptografar fazendo o processo inverso.
- Compreendi a **Criptografia Simétrica**: usa a **mesma chave** para criptografar e descriptografar. É rápida e eficiente para grandes volumes de dados, mas tem o **Key Distribution Problem** (como compartilhar a chave com segurança sem que alguém intercepte?).
- Aprendi a **Criptografia Assimétrica**: usa **duas chaves matematicamente ligadas** — uma **Public Key** (pode ser compartilhada) e uma **Private Key** (mantida em segredo). Resolve o problema da distribuição de chaves (ex.: analogia da caixa de correio: qualquer um deposita, só o dono abre).
- Entendi o **modelo híbrido usado no HTTPS**: a criptografia assimétrica é usada no início para trocar uma chave simétrica com segurança; depois, a criptografia simétrica assume para transferir os dados em massa com velocidade.
- Compreendi o papel dos **Certificados Digitais e da Certificate Authority (CA)**: garantem que a chave pública recebida pertence realmente ao site legítimo e não a um impostor.
- Pratiquei com o jogo **"Secret Message Rescue"**, usando a Cifra de César para descriptografar mensagens interceptadas e criptografar novas mensagens.

**Dificuldade:** Não tive grandes dificuldades. Já tinha ouvido falar da Cifra de César, mas não sabia como funcionava na prática — agora entendi de verdade a mecânica. A parte que mais clareou foi a diferença entre **simétrica e assimétrica** e como as duas se complementam no HTTPS.

**Lição-chave:** A criptografia é a base para proteger a Confidencialidade e a Integridade. Simétrica é rápida para volume; assimétrica resolve a troca segura de chaves; e o HTTPS combina as duas. Entender essa mecânica é essencial para enxergar onde a segurança pode falhar e como os protocolos reais funcionam.

![Print da Sala](../images/cryptography-concepts-complete.jpg)
---

# Become a Hacker ✅

**Data:** 27/12/2026

**O que aprendi:**
- Compreendi o conceito de **Offensive Security**: testar sistemas de forma proativa para encontrar vulnerabilidades antes que atacantes reais o façam, sempre dentro de um escopo autorizado (**permission**).
- Conheci os principais termos da área: **Red Teaming**, **Penetration Test**, **Vulnerability**, **Exploit**, **Scope**, **Enumeration**, **Credentials**, **Authentication** e **Dictionary Attack**.
- Pratiquei enumeração manual e automatizada de diretórios em uma aplicação web: testando caminhos ocultos manualmente (`/sitemap`, `/login`, `/admin`) e depois usando o **Gobuster** (`gobuster dir --url ... -w ...`) para automatizar a descoberta.
- Entendi o conceito de **encadear fraquezas (chaining weaknesses)**: um problema aparentemente pequeno (como uma página de login oculta) pode levar a um impacto maior quando combinado com outra falha (senha fraca).
- Aprendi a explorar uma página de login com ataque de dicionário, primeiro testando manualmente a lista de senhas e depois automatizando com o **Hydra** (`hydra -l admin -P passlist.txt ... http-post-form ...`).
- Assimilhei a mentalidade do **Think Like a Hacker**: questionar suposições, testar o inesperado e pensar como um adversário.

**Dificuldade:** Não tive dificuldades — foi uma sala bem prática e muito gratificante. Foi a **primeira vez que rodei comandos como Gobuster e Hydra**, então ver as ferramentas funcionando na prática e automatizando os ataques foi muito bom.

**Lição-chave:** Segurança ofensiva é sobre testar dentro de regras e escopo definidos. Ferramentas como Gobuster e Hydra automatizam enumeração e força bruta, mas o diferencial está em encadear pequenas falhas e pensar como um atacante para encontrar o caminho de maior impacto.

![Print da Sala](../images/become-a-hacker-complete.jpg)
---

# Become a Defender ✅

**Data:** 27/12/2026

**O que aprendi:**
- Compreendi o papel da **Defensive Security (Blue Team)**: proteger sistemas, identificar pontos fracos e mitigar ataques, alinhando tudo aos pilares da **CIA Triad** (Confidencialidade, Integridade e Disponibilidade).
- Entendi que **antes de proteger, é preciso saber o que está protegendo**: mapear a infraestrutura do cliente e identificar os recursos (dispositivos de funcionários, servidores web, servidores de e-mail, firewall e a própria internet externa) para ter visibilidade do ambiente.
- Aprendi o ciclo de atuação defensiva: **Prevention** (prevenir antes do dano), **Detection** (detectar anomalias), **Mitigation** (agir durante o incidente para limitar o dano), **Analysis** (investigar logs e evidências para entender o ocorrido) e **Response and Improvement** (recuperar e melhorar as defesas).
- Desenvolvi o **Defender Mindset**: pensar na cadeia de ataque (um e-mail malicioso → workstation comprometida → roubo de credenciais → acesso ao banco de dados) e aplicar defesa em camadas, já que nenhuma ferramenta sozinha resolve tudo.
- Pratiquei na atividade interativa **Mapping Your City** e **Defending Your City**, associando componentes reais de infraestrutura à analogia de uma cidade (casas, prédios, correio, portão da cidade e o mundo exterior) e aplicando as defesas correspondentes.

**Dificuldade:** A sala foi bem tranquila e didática. A analogia da cidade ajudou muito a visualizar o ambiente, e o ponto que mais marcou foi justamente entender a importância de **primeiro mapear e conhecer os recursos** antes de sair aplicando defesas.

**Lição-chave:** Não dá para defender o que não se conhece. Segurança defensiva exige visibilidade da infraestrutura, entendimento de como o atacante pensa e aplicação de controles em camadas (prevenção, detecção, mitigação, análise e resposta) para proteger os sistemas de forma contínua.

![Print da Sala](../images/become-a-defender-complete.jpg)

---

## 📝 Resumo do Módulo

Este módulo fechou a trilha **Pre Security** conectando a teoria fundamental com a prática de ataque e defesa:

- **The CIA Triad** trouxe o alicerce conceitual: tudo gira em torno de proteger (ou comprometer) **Confidencialidade, Integridade e Disponibilidade**.
- **Cryptography Concepts** mostrou a ferramenta prática para garantir esses pilares, explicando a diferença entre criptografia **simétrica** (rápida, mas com o problema da distribuição de chaves) e **assimétrica** (resolve a troca de chaves), além de como o **HTTPS** combina as duas com o suporte de certificados digitais.
- **Become a Hacker** colocou a mão na massa pela ótica do atacante: enumeração com **Gobuster**, quebra de autenticação com **Hydra** e a mentalidade de encadear pequenas falhas.
- **Become a Defender** fechou o ciclo pela ótica da **Blue Team**: mapear a infraestrutura antes de proteger, entender a cadeia de ataque e aplicar defesa em camadas.

Foi uma transição perfeita: entendemos o que protegemos, como protegemos e como os dois lados (ofensivo e defensivo) pensam. Com isso, a base da trilha Pre Security está consolidada e pronta para os próximos passos.
