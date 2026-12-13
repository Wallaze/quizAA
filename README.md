# Projeto Quiz: Lançamento COPÉPODES ULTRA CONCENTRADO

Quiz de campanha do lançamento Copépodes Ultra Concentrado, com pontuação e bilhete premiado para engajar a comunidade do aquarismo marinho.

Este repositório contém o protótipo arquitetural e visual desenvolvido para a validação da nova campanha da **Academia do Aquário**.

O objetivo central do projeto é integrar um sistema de **Quiz interativo** à plataforma de e-commerce.

---

## Atualizações 06/07/26

**Desenvolvimento da imagem de referência**: modelo para atuar como CTA

**Construção da interface de destino**: Criação da página *quiz.html*. Estilização com base na página original

**Injeção de componentes na home**: Clone da página inicial para incluir um contêinier responsivo do bilhete premiado

**Entrega da Interface e Lógica do Quiz**: Página construída e estilizada com base no layout original

**Motor de Pontuação Integrado**: Valida as respostas e calcula o score final do usuário em tempo real

**Publicação do Repositório**: Disponibilização do código-fonte para auditoria e testes de usabilidade

---

## Próximos Passos (Backlog)


### Integração de Infraestrutura e Regras de Negócio

**Mapeamento da API**: Estruturação dos endpoints para comunicação de dados

**Configuração de Gatilhos (Triggers)**: Criação das regras que interceptam a finalização do quiz com sucesso

**Emissão Automatizada de Cupons**: Integração com o microsserviço gerador de cupons dinâmicos baseado na pontuação obtida

### Segurança e Deploy

**Camada de Segurança**: Implementação de validações contra manipulação de requisições HTTP (proteção contra geração massiva ou indevida de cupons)

**Deploy e Acoplamento**: Integração definitiva dos scripts e da página ao ambiente de produção do site principal
