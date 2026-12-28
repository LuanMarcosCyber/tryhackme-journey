# Module 6: How The Web Works

**Status do Módulo:** Concluido ✅

**Período:** 03/12/2026 - 17/12/2026

[← Voltar ao README](../README.md)

---

## Salas

| Sala | Data |
|---|---|
| DNS in detail | 15/12/2026  |
| HTTP in detail | 17/12/2026  |
| How Websites Work | 18/12/2026  |
| Putting it all together | 19/12/2026 |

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
---

# How Websites Work ✅

**Data:** 18/12/2026

**O que aprendi:**
- Compreendi a estrutura básica de um site: **Front End (Client-Side)** é o que o navegador renderiza, enquanto o **Back End (Server-Side)** processa as requisições e devolve as respostas.
- Entendi as três tecnologias base da web: **HTML** (estrutura e conteúdo), **CSS** (estilo visual) e **JavaScript** (interatividade e dinamismo).
- Aprendi a estrutura do **HTML** (tags/elementos como `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`, `<h1>`, `<p>`, além de atributos como `class`, `id` e `src`) e pratiquei corrigindo uma imagem quebrada e adicionando novas tags na página.
- Compreendi o básico de **JavaScript**: como manipular elementos do DOM via `document.getElementById().innerHTML` e usar eventos como `onclick` para tornar a página interativa.
- Estudei **Sensitive Data Exposure**: vulnerabilidade em que informações sensíveis (como credenciais de login) ficam expostas em comentários ou códigos-fonte no front-end, bastando inspecionar o código-fonte da página.
- Entendi o conceito de **HTML Injection**: quando a entrada do usuário não é sanitizada (filtrada) e é exibida diretamente na página, permitindo que o atacante injete código HTML ou JavaScript malicioso.

**Dificuldade:** A sala foi mais complexa que as anteriores. O ponto mais difícil foi realizar o **HTML Injection** na prática (Task 5) — tive que pesquisar como montar o código malicioso para inserir na caixa de texto e exibir o link para `http://hacker.com`, mas depois que entendi a lógica da falta de sanitização, consegui resolver.

**Lição-chave:** Todo site é dividido entre front-end e back-end, e o código-fonte no navegador está sempre visível ao usuário. Nunca confiar em dados inseridos pelo usuário e sempre sanitizar as entradas são regras essenciais para evitar vazamento de dados sensíveis e ataques como HTML Injection.

![Print da Sala](../images/how-websites-work-complete.jpg)
---

# Putting It All Together ✅

**Data:** 19/12/2026

**O que aprendi:**
- Revisei o fluxo completo de uma requisição web: o navegador pede o site → o **DNS** descobre o endereço IP do servidor → o computador conecta via **HTTP/HTTPS** → o servidor web devolve HTML, CSS, JS e imagens → o navegador renderiza a página.
- Conheci os componentes extras que ajudam a web a ser mais rápida e resiliente:
  - **Load Balancers:** distribuem o tráfego entre vários servidores usando algoritmos como *round-robin* ou *weighted*, além de fazerem **health checks** para verificar se os hosts estão vivos.
  - **CDN (Content Delivery Network):** hospeda arquivos estáticos (CSS, JS, imagens, vídeos) em servidores ao redor do mundo para entregar o conteúdo a partir do nó mais próximo do usuário.
  - **Databases:** armazenam e recuperam dados dos usuários (MySQL, MSSQL, MongoDB, Postgres etc.).
  - **WAF (Web Application Firewall):** fica entre a requisição e o servidor web para filtrar ataques comuns, tráfego de bots e limitar taxa de requisições por IP.
- Compreendi como funciona um **Web Server** (Apache, Nginx, IIS, NodeJS): ele entrega arquivos a partir do seu *root directory* (`/var/www/html` no Linux ou `C:\inetpub\wwwroot` no Windows).
- Aprendi sobre **Virtual Hosts**: permitem hospedar vários sites no mesmo servidor usando o header `Host` para mapear domínios para diretórios diferentes.
- Diferenciei conteúdo **Estático** (arquivos fixos entregues diretamente) de **Dinâmico** (gerado no **Backend** com linguagens como PHP, Python, NodeJS) e entendi que o cliente nunca vê o código do backend, apenas o HTML resultante.

**Dificuldade:** A sala foi tranquila e bem gostosa de fazer. A parte que mais testou meus conhecimentos foi a atividade de ordenar a sequência de acontecimentos de uma requisição web ("Putting It All Together"), que serviu como uma ótima revisão prática de tudo o que foi visto nos módulos anteriores.

**Lição-chave:** Um site funciona como um conjunto de peças: DNS resolve o endereço, Load Balancers e CDNs otimizam a entrega, Web Servers e Virtual Hosts servem o conteúdo, o Backend gera o dinamismo e o WAF protege tudo. Entender essa arquitetura completa é essencial para visualizar tanto o funcionamento normal da web quanto os pontos que podem ser explorados por atacantes.

![Print da Sala](../images/putting-it-all-together-complete.jpg)
---

## 📝 Considerações Finais do Módulo

O módulo **How The Web Works** fechou muito bem a base conceitual da web: sai da resolução de nomes com o **DNS**, passei pela comunicação crua do **HTTP/HTTPS**, entendi como o **Front-end e o Back-end** se conectam e finalizei visualizando a arquitetura completa com Load Balancers, CDNs, Web Servers e WAFs.

Mesmo com alguns conceitos densos para memorizar (como os tipos de registro DNS e os *Request Headers*), a curva de aprendizado foi bem tranquila e as práticas ajudaram a fixar o conteúdo. Agora sigo com uma visão muito mais clara de como a internet funciona por baixo dos panos e de onde ficam as principais superfícies de ataque em aplicações web.
