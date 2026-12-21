---
title: "I built a phishing-link analyzer in one day"
date: 2026-12-21 10:00:00 -0300
categories: [Projects, Cybersecurity]
tags: [phishing, python, open-source]
description: "An educational Python tool that explains phishing indicators: brand imitation, URL redirects and domain registration age via RDAP."
---

Everyone knows the message: *"Your account will be blocked. Verify your password here."* The link looks almost right. Almost is where the scam lives.

So my first security project is a tool that reads that "almost": [**phish-or-not**](https://github.com/0x52r/phish-or-not). Give it a suspicious URL and it explains the signs it finds, in English or Portuguese. I developed three versions on the first day.

It's an educational command-line tool written in Python, with no external dependencies. It estimates risk using heuristics rather than confirming whether a site is malicious.

## v0.1 — Reading the disguise

The first version scores several characteristics a careful reader might notice:

- **Brand imitation** — does the address resemble a brand but differ from its known domains?
- **Lookalike characters** — a digit such as `1` in place of a letter such as `l`.
- **Unusual URL structure** — multiple subdomains, an IP address instead of a hostname or other patterns worth investigating.

Each indicator contributes to an explanatory risk score. These are clues, not proof: legitimate sites can trigger them too.

## v0.2 — Following the shortener

A shortened URL can hide its destination. v0.2 attempts to resolve recognized shortening services automatically using HTTP HEAD requests, and can optionally follow redirects for other links. It analyzes the last destination identified by that process.

Resolution has limits: a server may not support HEAD, some redirects depend on scripts or browser context, and a chain may be incomplete. A network request can also expose your IP address and activate tracking associated with the URL. For text-only analysis without network requests, use `--offline`.

## v0.3 — How old is this domain?

Recently registered domains can be a useful risk indicator. v0.3 queries registration data through RDAP (Registration Data Access Protocol), the standardized successor to WHOIS.

The current scoring rules assign additional points to domains registered less than 30, 90 or 180 days ago, with more points for newer registrations. If the registration data isn't available, no age-based points are added. The absence of information should not be mistaken for evidence of safety.

Established domains can also be compromised or host malicious content. And the tool currently uses an approximation to identify the registrable domain, which can be wrong for certain domain suffixes.

## Try the tool

The [project README](https://github.com/0x52r/phish-or-not) explains installation and usage. Once you have the project locally, you can start with an explicitly offline demonstration:

```bash
python3 phish_or_not.py "https://paypa1.example/login" --offline --lang en
```

The `.example` suffix is reserved for documentation. This example doesn't require contacting a suspicious website.

## What I learned

Phishing combines social engineering and technology. Recognizing suspicious patterns helps, but a convincing-looking URL can still lead to a dangerous page.

The score is **not a probability of phishing**, and a low score doesn't prove that a link is safe. The tool doesn't inspect page content or replace independent verification through an official channel.

Next on the roadmap: a web version. Before hosting it publicly, I need to validate its detection accuracy and address the risks of accepting user-supplied URLs, including server-side request forgery (SSRF), redirect validation and the privacy of links that may contain sensitive tokens. 🎣

### Further reading

- [ICANN — Registration Data Access Protocol (RDAP)](https://www.icann.org/rdap/)
- [Public Suffix List](https://publicsuffix.org/)
- [OWASP — SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)

---

## Eu construí um analisador de links de phishing em um dia

Todo mundo conhece a mensagem: *"Sua conta será bloqueada. Verifique sua senha aqui."* O link parece quase certo. É no "quase" que mora o golpe.

Meu primeiro projeto de segurança é uma ferramenta que lê esse "quase": [**phish-or-not**](https://github.com/0x52r/phish-or-not). Informe uma URL suspeita e ela explica os sinais que encontrou, em inglês ou português. Desenvolvi três versões no primeiro dia.

É uma ferramenta educacional de linha de comando, escrita em Python e sem dependências externas. Ela estima o risco usando heurísticas, em vez de confirmar se um site é malicioso.

## v0.1 — Lendo o disfarce

A primeira versão pontua algumas características que um leitor atento poderia perceber:

- **Imitação de marca** — o endereço se parece com uma marca, mas é diferente dos seus domínios conhecidos?
- **Caracteres visualmente semelhantes** — um número como `1` no lugar de uma letra como `l`.
- **Estrutura incomum da URL** — vários subdomínios, um endereço IP no lugar de um hostname ou outros padrões que merecem investigação.

Cada indicador contribui para uma pontuação de risco acompanhada de explicações. São indícios, não provas: sites legítimos também podem apresentar essas características.

## v0.2 — Seguindo o encurtador

Uma URL encurtada pode esconder seu destino. A v0.2 tenta resolver automaticamente os serviços de encurtamento conhecidos por meio de requisições HTTP HEAD e permite, opcionalmente, seguir redirecionamentos de outros links. Ela analisa o último destino identificado nesse processo.

A resolução tem limites: um servidor pode não aceitar HEAD, alguns redirecionamentos dependem de scripts ou do contexto do navegador, e a cadeia pode ficar incompleta. Uma requisição de rede também pode expor seu endereço IP e ativar mecanismos de rastreamento associados à URL. Para analisar apenas o texto, sem requisições de rede, use `--offline`.

## v0.3 — Qual é a idade desse domínio?

Domínios registrados recentemente podem representar um indicador de risco. A v0.3 consulta os dados de registro via RDAP (Registration Data Access Protocol), o sucessor padronizado do WHOIS.

As regras atuais atribuem pontos adicionais a domínios registrados há menos de 30, 90 ou 180 dias, com pontuações maiores para registros mais recentes. Se os dados estiverem indisponíveis, nenhum ponto relacionado à idade é acrescentado. A ausência dessa informação não deve ser confundida com evidência de segurança.

Domínios antigos também podem ser comprometidos ou hospedar conteúdo malicioso. Além disso, atualmente a ferramenta utiliza uma aproximação para identificar o domínio registrável, que pode falhar para determinados sufixos.

## Experimente a ferramenta

O [README do projeto](https://github.com/0x52r/phish-or-not) explica como instalar e utilizar a ferramenta. Com o projeto em sua máquina, você pode começar com uma demonstração explicitamente offline:

```bash
python3 phish_or_not.py "https://paypa1.example/login" --offline --lang pt
```

O sufixo `.example` é reservado para documentação. Esse exemplo não exige contato com um site suspeito.

## O que aprendi

Phishing combina engenharia social e tecnologia. Reconhecer padrões suspeitos ajuda, mas uma URL aparentemente legítima ainda pode levar a uma página perigosa.

A pontuação **não representa uma probabilidade de phishing**, e uma nota baixa não comprova que o link seja seguro. A ferramenta não inspeciona o conteúdo da página nem substitui a verificação independente por um canal oficial.

Próximo passo do roteiro: uma versão web. Antes de disponibilizá-la publicamente, preciso validar a qualidade da detecção e tratar os riscos de receber URLs enviadas por usuários, incluindo falsificação de requisições do lado do servidor (SSRF), validação de redirecionamentos e privacidade de links que possam conter tokens sensíveis. 🎣

### Para saber mais

- [ICANN — Registration Data Access Protocol (RDAP)](https://www.icann.org/rdap/)
- [Public Suffix List](https://publicsuffix.org/)
- [OWASP — SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
