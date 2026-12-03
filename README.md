<p align="center">
  <img src="assets/header.svg" alt="DevKima. Software que sobrevive fora da minha máquina." width="100%">
</p>

<p align="center">
  <a href="https://argosleads.com"><img alt="argosleads.com" src="https://img.shields.io/badge/argosleads.com-161C24?style=for-the-badge&labelColor=161C24&color=161C24"></a>
  <a href="https://github.com/DevKima/argos"><img alt="Argos" src="https://img.shields.io/badge/vitrine%20do%20Argos-6B4E33?style=for-the-badge&labelColor=6B4E33&color=6B4E33"></a>
  <a href="https://github.com/DevKima/engineering-excellence"><img alt="engineering-excellence" src="https://img.shields.io/badge/skill%20open%20source-2C5361?style=for-the-badge&labelColor=2C5361&color=2C5361"></a>
</p>

<br>

```text
caio@devkima:~$ cat missao.txt

Construo software que precisa sobreviver
fora da minha máquina:

> instalador que roda no Windows de outra pessoa
> banco que isola um cliente do outro
> licença que não se burla com o inspetor do navegador
> texto legal que aguenta a LGPD

A maior parte do meu trabalho é privada.
O que dá para mostrar está abaixo.
```

<br>

## Missões em órbita

<a href="https://github.com/DevKima/argos"><img src="assets/mission-argos.svg" alt="Argos: prospecção B2B local para Windows. 691 testes, dados pessoais cifrados no disco, nenhum envio sem confirmação." width="100%"></a>

Encontra empresas reais por nicho e cidade, cruza com o cadastro de CNPJ da Receita Federal, pontua o
encaixe com IA e monta listas prontas para contato. Electron e React na frente, SQLite cifrado na máquina
do cliente, Supabase só para conta e licença. A busca para em `review` e o disparo exige confirmação
manual, porque outreach automático queima o domínio de quem comprou.

<sub>Electron · React · TypeScript · SQLite · Supabase · Stripe · Gmail API</sub>

<br><br>

<a href="https://github.com/DevKima/engineering-excellence"><img src="assets/mission-skill.svg" alt="engineering-excellence: skill para agentes de código de IA. 4 ferramentas, 0 dependências, regras cobradas de 0 a 100% no teste." width="100%"></a>

Cada erro que o agente comete vira uma checagem automática (tipo, regra de lint, teste, restrição no
banco) em vez de mais uma linha de instrução. Vem com quatro ferramentas que medem o quanto dá para
confiar num agente dentro de um repositório. Baseada na palestra "All Code Is Slop (Except Mine)", da
Lauren Tan.

<sub>Claude Code · Codex · Cursor · Node · MIT</sub>

<br><br>

<a href="https://github.com/DevKima/project-brief"><img src="assets/mission-brief.svg" alt="project-brief: skill para agentes de código de IA. 5 perguntas feitas uma vez, guardadas no BRIEF.md, testada em 4 cenários." width="100%"></a>

Antes de construir, o agente faz cinco perguntas ao dono, uma vez só: o que o app faz, que problema
resolve, o que se faz hoje no lugar, quem mais ganha e como saber que ficou pronto. As respostas ficam num
`BRIEF.md` que toda sessão nova lê, e a última vira critérios conferidos por teste.

<sub>Claude Code · Codex · Cursor · MIT</sub>

<br>

## Arsenal

| Camada | O que eu uso |
| --- | --- |
| **Desktop** | Electron, React, Vite, TypeScript, Tailwind |
| **Backend** | Postgres com RLS, Edge Functions em Deno, Supabase Auth |
| **Dados** | SQLite com better-sqlite3, Drizzle, AES-256-GCM para PII |
| **Integrações** | Stripe, Gmail API, OpenStreetMap, Apify, Claude, GPT, Gemini |
| **Web** | HTML e CSS escritos à mão, CSP estrita, Apache |
| **Teste** | Vitest, Playwright, red team multiagente |

<br>

## Protocolos

**Lógica pura no contrato, efeito colateral na borda.** Quota, licença e template
não tocam disco nem rede, então rodam em teste sem subir a aplicação. É o que
permite uma suíte de centenas de testes que roda em segundos.

**O comentário explica a decisão, não o código.** Se está escrito no arquivo, é
porque alguém no futuro ia desfazer aquilo sem saber o que quebra.

**Segurança é fronteira, não camada.** O que o servidor não guarda não vaza. O que
é verificado por assinatura não se falsifica apontando o domínio para `localhost`.

**Nenhum segredo entra no Git.** Nem uma vez, nem em branch de teste. O histórico
guarda para sempre.

<br>

---

<p align="center">
  <sub>
    <code>caio@devkima:~$ contato</code> &nbsp; <a href="https://argosleads.com">argosleads.com</a>
  </sub>
</p>
