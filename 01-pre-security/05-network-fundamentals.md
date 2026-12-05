# Module 5: Network Fundamentals

**Status do Módulo:** Em Andamento ⌛

**Período:** 24/11/2026 - A finalizar

[← Voltar ao README](../README.md)

---

## Salas

| Sala | Data |
|---|---|
| What is Networking? | 24/11/2026  |
| Intro to Lan | 25/11/2026   |
| OSI Model | 01/12/2026 |
| Packets & Frames | 02/12/2026 |
| Extending Your Network | 03/12/2026   |

---
### What is Networking ✅

**Data:** 24/11/2026

**O que aprendi:**
- Entendi o conceito básico de rede como "coisas conectadas" e como isso se aplica à computação (de 2 a bilhões de dispositivos).
- Compreendi a diferença entre uma **Private Network** (rede local que conecta dispositivos próximos) e a **Internet** (uma rede gigante de redes públicas interconectadas).
- Aprendi como os dispositivos se identificam na rede através de dois endereços: o **IP Address** (que pode mudar, como um nome) e o **MAC Address** (o endereço físico fixo de fábrica, como uma impressão digital).
- Diferenciei endereços IP **IPv4** (32 bits, dividido em 4 octetos) e **IPv6** (128 bits, criado para resolver o esgotamento do IPv4).
- Descobri o conceito de **MAC Spoofing** (falsificação do endereço MAC) e como isso é usado na prática para burlar sistemas de segurança, como em redes Wi-Fi de hotéis que cobram por dispositivo.
- Pratiquei o uso do comando **Ping** (`ping <endereço>`), que usa o protocolo ICMP para testar a conectividade e a latência (tempo de resposta) entre dois dispositivos.

**Dificuldade:** A aula foi bem tranquila e introdutória. Não tive dificuldades significativas em absorver os conceitos.

**Lição-chave:** A identificação na rede (IP e MAC) é a base de toda a comunicação e, consequentemente, de toda a segurança. Entender como um dispositivo se apresenta na rede é o primeiro passo para entender como um atacante pode se passar por outro (Spoofing) e como o Blue Team pode detectar isso.

![Print da Sala](../images/what-is-networking-complete.jpg)

---
### Intro to LAN ✅

**Data:** 25/11/2026

**O que aprendi:**
- Compreendi as principais **Topologias de Rede** (Star, Bus e Ring), entendendo o funcionamento de cada uma e seus prós e contras (ex: a Star é a mais comum e escalável, mas cara; a Bus é barata, mas sofre com gargalos e ponto único de falha).
- Diferenciei o papel de dois dispositivos essenciais: o **Switch** (conecta dispositivos dentro da mesma rede e envia dados apenas para o destinatário correto, evitando tráfego desnecessário) e o **Router** (conecta redes diferentes e faz o roteamento dos dados).
- Entendi o conceito de **Subnetting** (dividir uma rede grande em redes menores e mais eficientes), compreendendo os tipos de endereços dentro dela (Network, Host e Default Gateway).
- Aprendi como os dispositivos encontram uns aos outros fisicamente usando o protocolo **ARP** (Address Resolution Protocol), que faz a ponte entre o IP e o MAC Address.
- Estudei o processo do **DHCP** (Dynamic Host Configuration Protocol) e como ele atribui IPs automaticamente na rede através do "handshake" (Discover, Offer, Request, ACK).

**Dificuldade:** A sala foi bem densa e com bastante informação teórica, mas os conceitos fluíram bem porque eu já tinha visto a grande maioria deles na faculdade. Achei muito bom rever e aprofundar o assunto das topologias, pois é ótimo saber diferenciar bem cada uma e entender os motivos por trás de cada design.

**Lição-chave:** Entender como a rede é desenhada (topologia) e como os dispositivos se comunicam e se identificam (Switch, Router, ARP, DHCP) é a base de qualquer investigação. Na segurança, saber como o tráfego flui fisicamente e logicamente permite identificar onde colocar defesas (como firewalls) e entender como um atacante pode abusar de protocolos (como ARP Spoofing) para interceptar dados.

![Print da Sala](../images/intro-to-lan-complete.jpg)

---
### OSI Model ✅

**Data:** 28/11/2026

**O que aprendi:**
- Revisei o **Modelo OSI** (Open Systems Interconnection), a estrutura de 7 camadas que padroniza como os dispositivos de rede enviam, recebem e interpretam dados.
- Entendi o funcionamento de cada camada de baixo para cima:
  - **Physical (1):** O hardware e os sinais elétricos (0s e 1s).
  - **Data Link (2):** Endereçamento físico usando o MAC Address da placa de rede (NIC).
  - **Network (3):** Roteamento e endereçamento lógico (IP), decidindo o melhor caminho para os dados.
  - **Transport (4):** Controle de transmissão, com foco na diferença entre **TCP** (garante a entrega e a ordem, ideal para e-mails e downloads) e **UDP** (rápido, mas não garante a entrega, ideal para vídeos e jogos).
  - **Session (5):** Criação, gerenciamento e encerramento das conexões (sessões) entre os dispositivos.
  - **Presentation (6):** Atua como tradutora, padronizando formatos de dados (como criptografia para HTTPS) para que sistemas diferentes se entendam.
  - **Application (7):** A camada mais próxima do usuário, onde rodam os protocolos (HTTP, DNS, FTP) e as interfaces gráficas.

**Dificuldade:** A sala foi ótima e sem grandes dificuldades. Foi excelente para relembrar e consolidar como a comunicação em rede funciona na prática.

**Lição-chave:** O Modelo OSI é o mapa definitivo das redes. Ele permite isolar problemas: se um site não abre, o analista pode ir testando camada por camada (o cabo está conectado? o IP está correto? o firewall bloqueou a porta?) para encontrar a falha de forma estruturada, além de entender em qual camada as vulnerabilidades e ataques estão ocorrendo.

![Print da Sala](../images/osi-model-complete.jpg)

---
### Packets & Frames ✅

**Data:** 01/12/2026

**O que aprendi:**
- Diferenciei o que é um **Pacote** e o que é um **Frame**: o pacote pertence à Camada 3 (Rede) e contém os endereços IP (origem/destino); o frame pertence à Camada 2 (Enlace de Dados) e encapsula o pacote adicionando os endereços MAC físicos.
- Compreendi o conceito de **Encapsulamento**, onde as informações vão sendo "embrulhadas" com novos cabeçalhos à medida que descem as camadas do modelo OSI.
- Estudei a fundo o **TCP (Transmission Control Protocol)**, entendendo que ele é *connection-based*, ou seja, garante que os dados cheguem íntegros e na ordem correta.
- Analisei o **Three-way Handshake** (SYN, SYN/ACK, ACK) para estabelecer uma conexão, e o processo de encerramento seguro da conexão usando pacotes FIN e ACK.
- Entendi a função de cabeçalhos importantes do TCP, como *Source/Destination Port* (portas de comunicação), *Sequence Number* (ordem dos dados) e *Checksum* (verificação de integridade).

**Dificuldade:** O ponto principal foi realmente fixar a diferença entre o pacote e o frame, mas as ilustrações e analogias ajudaram bastante a entender o processo de encapsulamento e o handshake.

**Lição-chave:** O TCP é a base da internet confiável. Saber como funciona a sua comunicação (especialmente o Three-way Handshake e o uso de flags) é vital na segurança. Por exemplo, entender esse fluxo permite identificar ataques de *SYN Flood* (negação de serviço) ou farejar pacotes em uma rede para ver se uma conexão foi estabelecida de forma suspeita.

![Print da Sala](../images/packets-and-frames-complete.jpg)

---
### Extending Your Network ✅

**Data:** 03/12/2026

**O que aprendi:**
- Compreendi o **Port Forwarding**: como configurar o roteador para abrir uma "porta" e permitir que dispositivos de fora da rede local (Internet) acessem um serviço interno (como um servidor web).
- Entendi os conceitos de **Firewall**: como ele atua como um segurança na portaria (examinando o tráfego) e a diferença entre firewalls *Stateful* (que olham o contexto da conexão inteira) e *Stateless* (que olham apenas pacotes individuais).
- Diferenciei o funcionamento dos principais dispositivos: **Routers** (atuam na Camada 3, roteando pacotes entre redes) e **Switches** (que podem ser de Camada 2, entregando frames via MAC, ou de Camada 3, roteando via IP).
- Aprendi sobre **VLANs** (Virtual LANs), que permitem separar redes logicamente dentro do mesmo switch físico (ex: departamento de Vendas e Contabilidade), aumentando a segurança e organização.
- Compreendi a tecnologia **VPN (Virtual Private Network)**, que cria um túnel seguro e criptografado para transitar dados pela internet (muito usado para privacidade e para conectar filiais, além do próprio TryHackMe).
- Pratiquei em simuladores de rede, enviando pacotes e configurando regras de firewall para bloquear tráfego malicioso.

**Dificuldade:** A sala tem muitos conceitos densos e diferentes. Demorei um pouco para entender como o **Port Forwarding** se aplica na prática hoje em dia, pois eu não conseguia visualizar a necessidade real dele no dia a dia, mas depois que a lógica da rede pública x rede privada encaixou, ficou claro.

**Lição-chave:** A infraestrutura de rede moderna é dividida por camadas e dispositivos específicos. Saber onde ficam os "botões de controle" (o Roteador gerencia o tráfego e o port forwarding, o Firewall filtra quem passa, o Switch organiza a rede local e a VPN protege os dados) é essencial para desenhar redes seguras e entender como um atacante pode explorar a má configuração desses equipamentos.

![Print da Sala](../images/extending-your-network-complete.jpg)

---
---

## 📝 Resumo do Módulo: Networking Fundamentals

Se os módulos anteriores me mostraram como o computador funciona por dentro (Hardware e Software), este módulo me mostrou **como o mundo se conecta**. Foi a base para entender como os dados viajam de um ponto a outro e como as redes são estruturadas.

A linha de raciocínio que construí aqui foi:

1. **O Básico e as Redes Locais (What is Networking e Intro to LAN):** Comecei entendendo o que é uma rede e como os dispositivos se identificam (IP e MAC). Depois, vi como as redes locais (LANs) são desenhadas fisicamente (Topologias Star, Bus, Ring) e aprendi sobre os protocolos que dão vida a elas, como o DHCP (que distribui IPs) e o ARP (que descobre o MAC).
2. **A Teoria da Comunicação (OSI Model):** Estudei o mapa definitivo da comunicação: as 7 camadas do modelo OSI. Entender essa separação (do cabo físico até a aplicação do usuário) é o que permite isolar problemas de rede e entender onde cada tecnologia atua.
3. **A Prática (Packets & Frames):** Desci ao detalhe de como a informação é fatiada e "embalada" (encapsulamento). Vi a diferença entre Pacotes (Camada 3, IP) e Frames (Camada 2, MAC) e como o TCP usa o *Three-way Handshake* (SYN, SYN/ACK, ACK) para garantir que os dados cheguem perfeitamente.
4. **Expandindo e Protegendo (Extending Your Network):** Por fim, vi como as redes crescem e se protegem. Aprendi sobre Port Forwarding (expor serviços para a internet), Firewalls (filtros de tráfego), VLANS (separação lógica) e VPNs (túneis seguros e criptografados).

**Conclusão:** Redes é, sem dúvida, o coração da cibersegurança. Sem entender como o tráfego flui (seja na camada física ou lógica) e como os dispositivos conversam, não é possível defender uma infraestrutura. Saber o que é um roteador, como um firewall toma decisões e como o TCP estabelece conexões me deu a base necessária para, no futuro, analisar pacotes e detectar ataques. Foi um módulo essencial.

---
