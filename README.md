<h1 align="center">João Victor de Moraes da Cruz</h1>

<p align="center"><strong>Engenharia de Software · Produto full-stack · Sistemas locais</strong></p>

<p align="center">
  <a href="https://app.deskimperial.online/login"><img alt="Desk Imperial — experimentar a demonstração" src="https://img.shields.io/badge/Desk%20Imperial-Ver%20demo-087CF0?style=for-the-badge&logo=github&logoColor=white"></a>
  <a href="https://github.com/Victorzinn704/InterpretaAI"><img alt="InterpretaAI — projeto Android" src="https://img.shields.io/badge/InterpretaAI-Android-F5C518?style=for-the-badge&logo=android&logoColor=172033"></a>
  <a href="https://www.linkedin.com/in/jo%C3%A3ovictorcruz2000/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Contato-0A66C2?style=for-the-badge&logoColor=white"></a>
</p>

<p align="center">
  <a href="#projetos-em-destaque">Projetos</a> ·
  <a href="#mapa-técnico">Mapa técnico</a> ·
  <a href="#stack-por-frente">Stack</a> ·
  <a href="#atividade-no-github">Atividade</a> ·
  <a href="#english">English</a>
</p>

## Projetos em destaque

### Desk Imperial · Meu projeto principal

Criei o Desk Imperial para conectar **PDV, salão, estoque e financeiro** em um só produto para pequenos comércios. A operação atualiza comandas em tempo real e tem interfaces próprias para o balcão e para o celular.

<a href="assets/desk-imperial/pdv-desktop.png"><img src="assets/desk-imperial/pdv-desktop.png" alt="Interface atual do Desk Imperial no modo demonstração: três produtos da cafeteria, dois itens no rascunho e o total do pedido de R$ 19" width="800"></a>

<sub>Captura da versão web em produção, feita em 4 de dezembro de 2026 com dados da demonstração.</sub>

**Next.js · NestJS · PostgreSQL · Redis · Socket.IO**

[Abrir a demo](https://app.deskimperial.online/login) · [Ver o PDV móvel](assets/desk-imperial/pdv-mobile.png) · [Código e galeria](https://github.com/Victorzinn704/Desk-Imperial-Open-Source#screenshots) · [Saúde da API](https://api.deskimperial.online/api/v1/health)

### InterpretaAI · Alfabetização por voz

MVP Android desenvolvido no **HACKTUDO 2026**. A criança escuta uma história, ajuda os personagens a avançar e leva a atividade para a conversa com a turma. A galeria mostra como voz, quadrinhos e interação aparecem no aplicativo.

<p>
  <a href="https://github.com/Victorzinn704/InterpretaAI/blob/main/docs/GALLERY.md"><img src="https://raw.githubusercontent.com/Victorzinn704/InterpretaAI/main/output/screenshots/story-pack/storypack-1-gibi-360x640.png" width="154" alt="Quadrinho narrado na atividade A maçã da LÉIA"></a>
  <a href="https://github.com/Victorzinn704/InterpretaAI/blob/main/docs/GALLERY.md"><img src="https://raw.githubusercontent.com/Victorzinn704/InterpretaAI/main/output/screenshots/story-pack/storypack-3-palavra-360x640.png" width="154" alt="Atividade de formar a palavra maçã"></a>
</p>

**Kotlin · Jetpack Compose · Java · Spring Boot**

[Galeria do app](https://github.com/Victorzinn704/InterpretaAI/blob/main/docs/GALLERY.md) · [Baixar APK](https://github.com/Victorzinn704/InterpretaAI/releases/latest) · [Código](https://github.com/Victorzinn704/InterpretaAI)

## Mapa técnico

| Área | Projeto e implementação | Onde explorar |
| --- | --- | --- |
| Áudio em tempo real | **TX Realtime Translator** · Captura de microfone e áudio do sistema via WASAPI, transcrição local e runtime opcional em Rust. | [Guia Windows](https://github.com/Victorzinn704/TX-Tradutor-em-REALTIME/blob/main/docs/GUIA-DE-USO-WINDOWS.md) · [Testes](https://github.com/Victorzinn704/TX-Tradutor-em-REALTIME/blob/main/docs/MATRIZ-DE-TESTES-E-EVIDENCIAS.md) |
| Produto SaaS | **RH Insights** · Gestão de pessoas com React, Firebase e Gemini, com regras de isolamento entre organizações. Em estabilização. | [Arquitetura](https://github.com/Victorzinn704/RH-Insights/blob/main/ARCHITECTURE.md) · [Modelo de dados](https://github.com/Victorzinn704/RH-Insights/blob/main/DATA_MODEL.md) |
| Sistemas em C | **Fork Task Runner** · Executor POSIX com processos filhos, fila FIFO e concorrência limitada. | [Código](https://github.com/Victorzinn704/fork-task-runner-c) · [Compilar e testar](https://github.com/Victorzinn704/fork-task-runner-c/blob/main/docs/quickstart.en.md) |
| Frontend interativo | **Encaos** · Jogo em TypeScript e Canvas 2D, com motor testável, teclado e controles de toque. | [Jogar no navegador](https://victorzinn704.github.io/encaos/) · [Código](https://github.com/Victorzinn704/encaos) |

### Mais projetos

- [**Project Sentinel**](https://github.com/Victorzinn704/project-sentinel) · Gateway local em Go com políticas de acesso, auditoria e SQLite.
- [**C/C++ e redes**](https://github.com/Victorzinn704/Aprendendo-em-C-e-C-) · Estruturas de dados, simulação de rede e [demo interativa](https://victorzinn704.github.io/Aprendendo-em-C-e-C-/).
- [**Gerenciador de Tarefas**](https://github.com/Victorzinn704/Gerenciador-de-Tarefas-) · React, tema claro/escuro e testes de interface. [Abrir demo](https://victorzinn704.github.io/Gerenciador-de-Tarefas-/).
- [**Repertório Mesa**](https://github.com/Victorzinn704/repertorio-mesa) · Catálogo musical local em Python com cadastro atômico e integração opcional com DigCrate.

[Ver todos os repositórios públicos](https://github.com/Victorzinn704?tab=repositories)

## Stack por frente

| Produto web | Backend e dados |
| --- | --- |
| ![React, Next.js, TypeScript, Vite e Tailwind](https://skillicons.dev/icons?i=react,nextjs,ts,vite,tailwind&theme=light) | ![Node.js, NestJS, Prisma, PostgreSQL, Redis e Firebase](https://skillicons.dev/icons?i=nodejs,nestjs,prisma,postgres,redis,firebase&theme=light) |
| **Android e sistemas locais** | **Infraestrutura e qualidade** |
| ![Kotlin, Java, C, C++, Python, Rust e Go](https://skillicons.dev/icons?i=kotlin,java,c,cpp,py,rust,go&theme=light) | ![Docker, Linux, Nginx, GitHub Actions, Jest e Vitest](https://skillicons.dev/icons?i=docker,linux,nginx,githubactions,jest,vitest&theme=light) |

## Como desenvolvo

Gosto de deixar cada projeto avaliável pelo próprio repositório. Documentar a arquitetura, mostrar como rodar, registrar testes e explicitar o estado da entrega fazem parte do trabalho.

| O que quero mostrar | Exemplos no portfólio |
| --- | --- |
| Decisões de arquitetura | [Módulos do Desk Imperial](https://github.com/Victorzinn704/Desk-Imperial-Open-Source/blob/main/docs/architecture/modules.md) · [Arquitetura do RH Insights](https://github.com/Victorzinn704/RH-Insights/blob/main/ARCHITECTURE.md) |
| Comportamento verificável | [Matriz de testes do tradutor](https://github.com/Victorzinn704/TX-Tradutor-em-REALTIME/blob/main/docs/MATRIZ-DE-TESTES-E-EVIDENCIAS.md) · [CI do Encaos](https://github.com/Victorzinn704/encaos/actions) |
| Experiência de uso | [Demo do Desk Imperial](https://app.deskimperial.online/login) · [Galeria do InterpretaAI](https://github.com/Victorzinn704/InterpretaAI/blob/main/docs/GALLERY.md) |
| Limites da entrega | [Estado do MVP do InterpretaAI](https://github.com/Victorzinn704/InterpretaAI/blob/main/docs/MVP_STATUS.md) · [Hardware e execução do tradutor](https://github.com/Victorzinn704/TX-Tradutor-em-REALTIME#visão-geral) |

**Foco atual** · Evoluir a operação web e móvel do Desk Imperial, documentar o MVP do InterpretaAI e aprofundar sistemas locais com áudio, C e Rust.

## Atividade no GitHub

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=Victorzinn704&amp;hide_border=true&amp;theme=dark&amp;locale=pt_BR">
    <img alt="Sequência de atividade no GitHub" src="https://streak-stats.demolab.com?user=Victorzinn704&amp;hide_border=true&amp;locale=pt_BR" width="495">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Victorzinn704/Victorzinn704/output/github-snake-dark.svg">
    <img alt="Animação com o histórico de contribuições no GitHub" src="https://raw.githubusercontent.com/Victorzinn704/Victorzinn704/output/github-snake.svg" width="750">
  </picture>
</p>

[Repositórios com atualização recente](https://github.com/Victorzinn704?tab=repositories&sort=updated)

## English

I'm a Software Engineering student and the creator of **Desk Imperial**, an open source platform with a web POS, live orders, inventory, and finance. My projects also include **InterpretaAI**, an Android literacy MVP, and a **real-time Windows audio translator** with Python and Rust.

[Desk Imperial](https://github.com/Victorzinn704/Desk-Imperial-Open-Source) · [InterpretaAI](https://github.com/Victorzinn704/InterpretaAI) · [Realtime Translator](https://github.com/Victorzinn704/TX-Tradutor-em-REALTIME)
