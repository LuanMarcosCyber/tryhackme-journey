# Module 6: How The Web Works

**Status do Módulo:** ⌚ A Concluir

**Período:** -

[← Voltar ao README](../README.md)

---

## Salas

| Sala | Data |
|---|---|
| DNS in detail | 15/12/2026  |
| HTTP in detail | 17/12/2026  |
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
---
# HTTP in Detail ✅

**Data:** 05/12/2026

**O que aprendi:**
- Compreendi a diferença entre **HTTP** (protocolo de comunicação para transferência de dados web, como HTML, imagens e vídeos) e **HTTPS** (versão segura com criptografia, garantindo que os dados não sejam interceptados e que o servidor não seja falsificado).
- Entendi a estrutura de uma **URL (Uniform Resource Locator)**: *Scheme* (protocolo), *User* (autenticação), *Host/Domain*, *Port* (80 para HTTP, 443 para HTTPS), *Path*, *Query String* (parâmetros extras) e *Fragment* (âncora na página).
- Aprendi como funciona o ciclo de **Requisição e Resposta HTTP**: envio do método, caminho e versão (ex: `GET / HTTP/1.1`), seguido de cabeçalhos, linha em branco e corpo; e a resposta contendo código de status, cabeçalhos e os dados requisitados.
- Diferenciei os principais **HTTP Methods**: **GET** (obter dados), **POST** (enviar dados/criar registros), **PUT** (atualizar informações) e **DELETE** (remover registros).
- Estudei os **HTTP Status Codes**: 100-199 (Informação), 200-299 (Sucesso), 300-399 (Redirecionamento), 400-499 (Erro do cliente) e 500-599 (Erro do servidor), além dos códigos comuns como 200, 201, 301, 400, 401, 403, 404, 405, 500 e 503.
- Aprendi sobre **Headers** (cabeçalhos): dados extras enviados na requisição (como *Host*, *User-Agent*, *Content-Length*, *Accept-Encoding*) e na resposta (como *Set-Cookie*, *Cache-Control*, *Content-Type*, *Content-Encoding*).
- Compreendi o uso de **Cookies**: pequenos dados salvos no computador via cabeçalho `Set-Cookie` e reenviados ao servidor nas requisições seguintes para manter autenticação e estado (já que o HTTP é *stateless*).
- Pratiquei na ferramenta da sala (Task 7) montando requisições reais com métodos GET, POST, PUT e DELETE, passando parâmetros de URL e corpo da requisição.

**Dificuldade:**  O ponto mais difícil foi entender a aplicação prática dos **Common Request Headers** — não ficou 100% claro onde aquilo se aplica no dia a dia. Fica como ponto de atenção para eu reforçar e revisar esse conteúdo.

**Lição-chave:** O HTTP é a base da comunicação na web. Entender URLs, métodos, códigos de status, cabeçalhos e cookies é fundamental para compreender como aplicações web funcionam, fazer troubleshooting de requisições e identificar falhas de segurança (como manipulação de métodos, exposição de headers e falhas de autenticação via cookies).

![Print da Sala](../images/http-in-detail-complete.jpg)
