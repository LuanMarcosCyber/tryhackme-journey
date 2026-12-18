# Module 6: How The Web Works

**Status do Módulo:** ⌚ A Concluir

**Período:** -

[← Voltar ao README](../README.md)

---

## Salas

| Sala | Data |
|---|---|
| DNS in detail | ⌚ A Concluir  |
| HTTP in detail | ⌚ A Concluir  |
| How Websites Work | ⌚ A Concluir  |
| Putting it all together | ⌚ A Concluir |

---
# DNS in Detail ✅

**Data:** 15/12/2026

**O que aprendi:**
- Compreendi o conceito de **DNS (Domain Name System)**: ele traduz nomes de domínio (como `tryhackme.com`) em endereços IP (como `104.26.10.229`), evitando que precisemos decorar números complexos.
- Entendi a **Hierarquia de Domínios**: Root (`.`), **TLD** (sendo *gTLD* como `.com`/`.org` ou *ccTLD* como `.co.uk`), **Second-Level Domain** e **Subdomain** (com limite total de 253 caracteres e regras específicas de caracteres).
- Diferenciei os principais **Tipos de Registro DNS**: **A** (IPv4), **AAAA** (IPv6), **CNAME** (aponta para outro domínio), **MX** (servidores de e-mail com prioridade) e **TXT** (texto livre para SPF, DMARC e validações).
- Aprendi o **fluxo de uma requisição DNS**: verificação de cache local → **Recursive DNS Server** (geralmente do ISP) → **Root Server** → **TLD Server** → **Authoritative Server** (que guarda os registros finais), com cache controlado pelo **TTL (Time To Live)**.
- Pratiquei com consultas DNS reais na ferramenta da sala, identificando registros CNAME, TXT, MX e A de um domínio.

**Dificuldade:** A sala é legal e bem tranquila de executar, mas tem bastantes conceitos novos para decorar. Demorei um pouco para fixar a ordem do fluxo de resolução e os detalhes de cada tipo de registro, então sei que preciso dar uma revisada para não confundir na prática.

**Lição-chave:** O DNS é a "agenda telefônica" da internet. Saber como funciona a hierarquia, os tipos de registro e o caminho de uma requisição é essencial para entender a resolução de nomes, fazer troubleshooting de rede e compreender como ataques baseados em DNS (spoofing, cache poisoning) podem explorar configurações incorretas.

![Print da Sala](../images/dns-in-detail-complete.jpg)
