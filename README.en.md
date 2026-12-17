[Português](https://github.com/Cloves-Jose/Cloves-Jose/blob/main/README.md) · **English**

# Hi, I'm Cloves Duarte Silva 👋

I'm a senior software developer based in Brazil. I work mainly on web and mobile front-ends, and on the back end too. I like understanding how things work underneath the frameworks.

## Featured project

### [frevo](https://github.com/Cloves-Jose/frevo)

A reverse proxy for local development that behaves like the one in production and shows you what happened to every request. Timeout, rate limiting and load balancing problems show up before the deploy.

![The frevo dashboard with live traffic, a 504 error and the explanation of where the request failed](https://raw.githubusercontent.com/Cloves-Jose/frevo/main/docs/images/dashboard.gif)

With an API running on port 3000 and Node.js 22.18 or newer:

```bash
npx frevo-proxy --target localhost:3000
```

- **Says who failed:** each error tells you whether it came from the proxy or from your code, and what to do about it
- **Reproduces production:** timeouts, size and rate limits, and load balancing with health checks
- **Simulates problems:** makes the backend slow and unreliable, so you can test how the client copes
- **Built from scratch:** HTTP/1.1 in TypeScript on raw TCP sockets, based on RFC 9112 and with no runtime dependencies

[npm package](https://www.npmjs.com/package/frevo-proxy) · [Releases](https://github.com/Cloves-Jose/frevo/releases)

## Technologies

- **Web front-end:** React, Angular, Vue, TypeScript
- **Mobile:** React Native
- **Back end:** Node.js
- **Tools:** Docker, Git

## Contact

[LinkedIn](https://www.linkedin.com/in/cloves-duarte-silva/) · [Email](mailto:clovesjsilva8@gmail.com)
