<p align="center"><img src="banner.webp" alt="Jarvis, sistema multiagente de IA" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white">
<img src="https://img.shields.io/badge/APIs_de_LLM-8B3DFF?style=for-the-badge">
<img src="https://img.shields.io/badge/testes-119_passando-2EA44F?style=for-the-badge">
</p>

# Jarvis, sistema pessoal de agentes de IA

Eu cansava de pedir ajuda para assistente que esquecia tudo, repetia o mesmo erro e falava que fez sem ter feito nada. Então construí o meu: agentes especializados que lembram do contexto, dividem o trabalho por área, executam tarefa de verdade no meu computador e no WhatsApp, e só confirmam depois de provar.

## O problema

Eu precisava de ajuda em várias frentes ao mesmo tempo: busca de emprego em TI, estudos, finanças, projetos e tarefas do dia a dia. Um assistente genérico esquecia contexto, repetia erro e não executava nada. Eu queria um sistema que lembrasse, dividisse o trabalho por especialidade e provasse que fez.

## Arquitetura

```mermaid
flowchart LR
    Lucas --> Robin[Robin, WhatsApp]
    Robin --> Jarvis[Jarvis, orquestrador]
    Jarvis --> Hunter[Hunter, vagas]
    Jarvis --> Jordan[Jordan, finanças]
    Jarvis --> Gestor de Carreira[Gestor de Carreira, carreira]
    Jarvis --> Sexta[Sexta-Feira, engenharia e QA]
    Hunter --> DB[(banco compartilhado)]
    Jordan --> DB
    Gestor de Carreira --> DB
    Sexta --> DB
    Jarvis --> LLM[APIs de LLM com rotação]
```

## O que cada agente faz

| Agente             | Para que serve                                                             |
| ------------------ | -------------------------------------------------------------------------- |
| Jarvis             | Orquestra os outros, decide quem faz o quê e cobra resultado               |
| Robin              | Interface no WhatsApp, recebe pedido, anota tarefa, devolve resposta       |
| Hunter             | Busca e tria vagas de TI pelas minhas regras, cidade, cargo e salário      |
| Jordan             | Controla ganhos e gastos, por exemplo corridas de Uber, km e valor por km  |
| Gestor de Carreira | Cuida da minha carreira, candidaturas, CV por vaga e entrevista |
| Sexta-Feira        | Engenharia e QA, testa, revisa código e barra mudança que quebra           |

## Qualidades que eu construí de propósito

- Memória que aprende: correção vira registro, revisão em lote e porteiro de avaliação antes de virar regra. O sistema não repete o mesmo erro calado.
- Prova antes de afirmar: tarefa só é confirmada depois de salvar e devolver o ID real. Teste automatizado roda antes de entregar, hoje 119 testes passando no núcleo.
- Rotação de modelos: quando uma API gratuita atinge o limite, o sistema troca de modelo sem parar o trabalho, com limite de tentativas para não queimar quota.
- Auto-cura com freio: erro tenta corrigir no máximo 2 vezes. Quota diária esgotada para na hora, sem loop infinito.
- Segurança por padrão: segredos fora do código, em arquivo de ambiente ignorado pelo Git. Acesso remoto só por chave, sem senha.
- Especialização real: cada agente tem função, memória e limite próprios. Ninguém faz tudo, ninguém invade a área do outro.

## Stack

Python, APIs REST, APIs de LLM, n8n, Selenium, Git e GitHub.

## Projetos irmãos

- Pipeline de vagas: coleta, filtra, remove duplicidade e guarda vaga organizada, com Python, n8n, APIs REST e LLM.
- Automação de notas fiscais: Python e Selenium imprimindo em sequência o que antes era clique por clique, com recuperação quando a página falha.
- Bots de WhatsApp: atendimento, agendamento e lembretes com IA.

## O que eu aprendi

Agente bom não é o que fala bonito, é o que lembra, executa e prova. A parte difícil não foi chamar a API, foi desenhar memória, limite, teste e recuperação para o sistema continuar confiável depois de semanas de uso real.

## Autor

Lucas de Oliveira Lima, Rio das Ostras, RJ. Estudante de Análise e Desenvolvimento de Sistemas, Python, automação e IA.

## Para que ele serve na prática

Gerenciar projeto sem eu virar secretário de mim mesmo. Tarefa, vaga, finanças e código no mesmo lugar, cada agente cuidando da sua parte e me cobrando resultado.

Construir site que não parece site de IA. Um site de pet shop que eu fiz foi feito com referência pesquisada antes, paleta fechada e identidade visual própria da marca, não identidade genérica de IA, foto real no lugar de ícone genérico, vitrine com os sacos de ração que a loja vende de verdade e um botão de WhatsApp por seção, não um em cada card. Site genérico de IA é template com texto bonito e nada da loja, o meu tem endereço, horário, produto real e pedido direto no WhatsApp da loja.

Produzir vídeo curto narrado igual aquelas historinhas famosas em 3D com a MediaFactory, projeto próprio e gratuito, pipeline com agentes por fase, roteiro, voz, imagem, legenda sincronizada e QA barrando vídeo curto ou imagem errada antes de entregar.

Chatbot de WhatsApp que atende, agenda e lembra, para conversa de loja não morrer porque ninguém estava online na hora.

## O diferencial

Assistente comum responde e esquece. O Jarvis lembra, executa, testa e prova. Correção minha vira regra só depois de revisão, tarefa só existe com ID salvo, erro tenta corrigir duas vezes e para, quota esgotada não vira loop. É sistema que eu uso todo dia para trabalhar, não demonstração bonita para print.

E tudo isso rodando com modelo gratuito com rotação entre modelos gratuitos, quando o limite de um acaba pula para outro. Não é projeto que só funciona pagando API cara, é sistema pensado para custar nada e continuar de pé.

Por trás, dois fluxos no n8n mantêm tudo andando: um é o relógio dos agentes, disparando cada um no seu horário e despachando tarefa da fila, o outro recebe a mensagem do WhatsApp e entrega para a Robin processar e salvar. Sem isso, agente só trabalha quando eu lembro de chamar.

## Dificuldade que eu tive

O difícil não foi fazer agente responder, foi fazer ele não mentir que fez. No começo tarefa era confirmada sem salvar, correção minha era esquecida na semana seguinte e erro de limite de modelo virava tentativa infinita queimando quota. Resolvi confirmando só com ID salvo, correção virando regra depois de revisão e freio de duas tentativas. Também já quebrei o sistema trocando memória sem teste, por isso hoje tem teste rodando antes de entregar.
