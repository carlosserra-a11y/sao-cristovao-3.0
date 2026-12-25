# São Cristóvão 3.0

Cardápio digital da hamburgueria São Cristóvão Burger (Palhoça/SC): burger que se desmonta com a rolagem, cardápio em abas, atendente que monta o pedido e finalização no **iFood**, o canal oficial da loja.
Detalhes, API e segurança: `README.md`.

## Situação (25/12/2026)

- No ar: https://carlosserra-a11y.github.io/sao-cristovao-3.0/ (só a parte estática).
- No GitHub Pages não há servidor: o atendente usa as respostas locais de `shared/`, sem Gemini.
- Última mudança no código: 11/10/2026.

## Comandos

Requer Node.js 22.18 ou mais novo.

```bash
npm install
npm run dev      # Express + Vite em http://localhost:3000
npm run lint     # tipos
npm test
npm run build
```

Push na `main` publica o site. Rode `lint`, `test` e `build` antes. Para usar o Gemini, copie `.env.example` para `.env` e preencha a chave; sem ela, o app funciona em modo de contingência.

## Onde fica

- `shared/storeConfig.ts`: dados da loja (contato, bairros, horário, taxa, link do iFood).
- `shared/menuData.ts`: itens, preços e fotos. `shared/pricing.ts`: adicionais.
- `shared/`: código usado pelo servidor **e** pelo navegador; nunca coloque segredos aqui.
- `server/`: Express em rotas, controllers, services e validators.
- `src/components/ScrollSequenceBackground.tsx`: animação do burger; quadros em `public/media/frames/`.
- `tests/`: testes com `node:test`.

## Decisões que devem ser mantidas

- Pedido finalizado no iFood. O site não coleta nome, telefone, endereço nem pagamento. O iFood não aceita carrinho de fora, por isso o resumo é copiável.
- Pedidos diretos via Twilio são legado e ficam desligados (`ENABLE_DIRECT_ORDERS`).
- Animação em quadros no canvas, não em `<video>`: o Safari do iPhone não funciona bem com vídeo controlado pela rolagem.
- O carrinho guarda só ids e quantidades; os preços são recalculados pelo cardápio.
- Chaves só no servidor, nunca em variáveis `VITE_*`.
- Serviço externo novo: liberar em `shared/csp.ts` e `public/_headers`, e carregar rastreador só após consentimento.

## Pontos desatualizados no README

- Ele diz que falta configurar o link do iFood, mas `ifoodUrl` já está preenchido em `shared/storeConfig.ts`.
- Ele cita `src/components/burger/`, que não existe mais.

## Próximos passos

- Trocar as fotos do Unsplash por fotos reais da loja.
- Preencher `privacyEmail` e pedir revisão jurídica dos textos legais.
- Revisar os pull requests abertos do Dependabot.
