# João Pedro Plinta

[![Portfólio do Pinguim](public/og.png)](https://joaoplintaportfolio.dev/)

Desenvolvedor full stack, do banco de dados ao kernel. Estudo Ciência da Computação no IFPR Campus Pinhais e construo sistemas que ficam no ar: SaaS, plataformas de evento e ferramentas de operação.

Este repositório é o código do meu portfólio, em **[joaoplintaportfolio.dev](https://joaoplintaportfolio.dev/)**. A abertura é uma capa de revista com o meu apelido, Pinguim, e cada projeto tem um estudo de caso com as decisões e os números conferidos no repositório de origem.

## Projetos em destaque

### [FlagForge](https://joaoplintaportfolio.dev/projetos/flagforge)
Plataforma de feature flags, rollout progressivo e cotas por plano, com control plane em Go e motor de avaliação em Rust. Avaliação determinística, rate limit e cota atômicos em Lua no Redis e rollback automático por taxa de erro.
[Ver o produto](https://flagforge-control-plane.fly.dev)

[![Página inicial do FlagForge](public/flagforge/landing.webp)](https://joaoplintaportfolio.dev/projetos/flagforge)

### [Plana](https://joaoplintaportfolio.dev/projetos/plana)
SaaS de agendamentos em produção: agenda online, profissionais, pacotes de sessões, planos e pagamentos. Projeto individual, multi-tenant, com PIX, cartão e webhook processado em fila.
[Ver o produto](https://www.planaapp.com.br/)

[![Painel do Plana](public/plana/dashboard.webp)](https://joaoplintaportfolio.dev/projetos/plana)

### [Hackathon IFPR](https://joaoplintaportfolio.dev/projetos/hackathon-ifpr)
Inscrições, equipes, submissões, jurados, resultado e certificados do 1º Hackathon do IFPR Campus Pinhais, em um único sistema. Nota ponderada com desempate, jurados com carga balanceada e plano B para o dia do evento.
[Ver o produto](https://hackathon-ifpr-production.up.railway.app/)

[![Distribuição de jurados do Hackathon IFPR](public/hackathon/jurados.webp)](https://joaoplintaportfolio.dev/projetos/hackathon-ifpr)

### [OficinaFlow](https://joaoplintaportfolio.dev/projetos/oficinaflow)
Ordens de serviço do recebimento à entrega: diagnóstico, orçamento por versão, aprovação do cliente, reserva de peças e reparo. Estoque em livro-razão, reserva tudo ou nada e 392 testes, com 11 classes de concorrência em PostgreSQL.
[Ver o produto](https://oficinaflow-production.up.railway.app)

[![Ordens do OficinaFlow](public/oficinaflow/ordens.webp)](https://joaoplintaportfolio.dev/projetos/oficinaflow)

### [Minicurso eBPF](https://joaoplintaportfolio.dev/projetos/ebpf-scitec)
Observabilidade direto do kernel, apresentada no SciTec do IFPR: a teoria do eBPF e um coletor que conta o tráfego TCP de um container sem ler o `/proc`.

### [TCC: custo de observar um sistema](https://joaoplintaportfolio.dev/projetos/tcc-monitoramento)
Benchmark do overhead de eBPF, Sysstat, Prometheus e Docker monitorando um WAF, em 960 execuções reprodutíveis. Em andamento, a defesa final ainda está por vir.
[Ver o laboratório](https://vnf-lab.up.railway.app/)

[![Tempo de resposta por ferramenta de monitoramento](public/tcc/tempo-resposta.webp)](https://joaoplintaportfolio.dev/projetos/tcc-monitoramento)

## Contato

- E-mail: joaopedrohenriqueplinta@gmail.com
- LinkedIn: [joao-pedro-plinta](https://linkedin.com/in/joao-pedro-plinta)
- GitHub: [@joaopedroplinta](https://github.com/joaopedroplinta)

Feito com React, TypeScript e Vite, hospedado na Vercel. Código sob licença [MIT](LICENSE).
