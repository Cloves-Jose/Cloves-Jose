**Português** · [English](https://github.com/Cloves-Jose/Cloves-Jose/blob/main/README.en.md)

# Olá, eu sou Cloves José Duarte Silva 👋

Sou desenvolvedor de software sênior no Brasil. Trabalho principalmente com front-end web e mobile, e também com back-end. Gosto de entender como as coisas funcionam por baixo dos frameworks.

## Projeto em destaque

### [frevo](https://github.com/Cloves-Jose/frevo/blob/main/README.pt-BR.md)

Reverse proxy para desenvolvimento local que se comporta como o de produção e mostra o que aconteceu com cada requisição. Assim, problemas de timeout, limite de requisições e balanceamento de carga aparecem antes do deploy.

![Painel do frevo com o tráfego ao vivo, um erro 504 e a explicação de onde a requisição falhou](https://raw.githubusercontent.com/Cloves-Jose/frevo/main/docs/images/dashboard.gif)

Com uma API rodando na porta 3000 e Node.js 22.18 ou superior:

```bash
npx frevo-proxy --target localhost:3000
```

- **Aponta quem falhou:** cada erro diz se veio do proxy ou do seu código, e o que fazer
- **Reproduz a produção:** timeouts, limites de tamanho e de requisições, e balanceamento de carga com health checks
- **Simula problemas:** deixa o backend lento e instável para testar como o cliente reage
- **Feito do zero:** HTTP/1.1 em TypeScript sobre sockets TCP, com base na RFC 9112 e sem dependências de runtime

[Pacote no npm](https://www.npmjs.com/package/frevo-proxy) · [Versões](https://github.com/Cloves-Jose/frevo/releases)

## Tecnologias

- **Front-end web:** React, Angular, Vue, TypeScript
- **Mobile:** React Native
- **Back-end:** Node.js
- **Ferramentas:** Docker, Git

## Contato

[LinkedIn](https://www.linkedin.com/in/cloves-duarte-silva/) · [E-mail](mailto:clovesjsilva8@gmail.com)
