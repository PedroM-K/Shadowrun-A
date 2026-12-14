# Shadowrun: Anarchy — Terminal de Runner

Aplicação web (PWA) e desktop (Electron) para criar e gerenciar fichas de *Shadowrun: Anarchy* localmente, sem depender de servidor externo.

Demo: https://pedrom-k.github.io/Shadowrun-A/

---

## O que tem no projeto

- Ficha interativa de Runner com controle de atributos, perícias, amps, equipamentos, dano e notas de sessão.
- Armazenamento local direto no navegador e funcionamento offline via Service Worker.
- Build opcional como aplicativo desktop via Electron (incluindo versão portátil para Windows).

---

## Rodar localmente

Requer **Node.js** e **Python 3**.

```bash
npm install
npm run bundle
```

Versão desktop (Electron):

```bash
npm run dev
```

Testes:

```bash
npm test
```

---

## Stack

JavaScript, HTML, CSS, Electron e Python (scripts de build).

---

## Licença

Consulte [LICENSE.md](./LICENSE.md) e [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md). Projeto independente de fã, sem vínculo oficial com os detentores da marca Shadowrun.

**Autor:** [Pedro Moreira de Souza](https://github.com/PedroM-K) — versão mais recente com nuvem disponível em [Shadowrun-Anarchy-Cloud](https://github.com/PedroM-K/Shadowrun-Anarchy-Cloud).
