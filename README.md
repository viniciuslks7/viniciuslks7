# Vinícius Oliveira

**Software Engineering · Agentes de IA, backend e automação**

<p>
  <a href="https://viniciuslks7.github.io/"><img src="assets/perfil/navegacao/portfolio.png" height="34" alt="Abrir portfólio"></a>
  <a href="https://www.linkedin.com/in/vinicius-oliveira-72698a1ab/"><img src="assets/perfil/navegacao/linkedin.png" height="34" alt="Abrir LinkedIn"></a>
  <a href="https://viniciuslks7.github.io/assets/cv/vinicius-oliveira-pt-br.pdf"><img src="assets/perfil/navegacao/cv-pt.png" height="34" alt="Baixar currículo em português"></a>
  <a href="https://viniciuslks7.github.io/assets/cv/vinicius-oliveira-en.pdf"><img src="assets/perfil/navegacao/cv-en.png" height="34" alt="Download résumé in English"></a>
</p>

![Inuyasha em uma gravura de montanhas, pinheiros e sol vermelho](assets/inuyasha-banner.webp)

## <img src="assets/perfil/marcas/origem.png" width="26" height="26" alt=""> Sobre mim

> Não importa o problema, eu resolvo.

Na **Ciplafe Móveis**, desenvolvo sistemas para a operação industrial. Trabalho com integrações, migração de bases e automação de rotinas do TOTVS Protheus. Na portaria, por exemplo, substituí os registros de papel e planilha por uma aplicação que reúne visitas, movimentações de frota e histórico de alterações. A equipe consegue continuar registrando os atendimentos mesmo quando o espelho de consulta no SQL Server está indisponível.

Antes, no **SESI**, desenvolvi sistemas educacionais em Python, automatizei rotinas de servidor e apoiei professores no uso de IA no ensino. Fora do trabalho, exploro outras formas de contar histórias com código. O Santuário Retsu nasceu dessa vontade de combinar programação, um mundo fictício e referências japonesas.

## <img src="assets/perfil/marcas/agentes.png" width="26" height="26" alt=""> Como trabalho com agentes de IA

Crio e orquestro **agentes de IA** com Codex e Claude Code e uso Cursor como IDE. Em uma tarefa maior, separo investigação, implementação e revisão. Cada agente recebe um escopo e um resultado esperado. Uso `AGENTS.md` e `CLAUDE.md` para registrar as convenções do repositório, os limites da mudança e os comandos de validação. Transformo procedimentos recorrentes em *skills* e conecto ferramentas e dados via MCP.

Um caso da portaria mostra como isso funciona. Um veículo pode sair às **23h58** e voltar às **00h07**. A regra pede que o retorno feche o movimento iniciado no dia anterior e preserve o horário original da saída. Com *Spec-Driven Development*, essa regra vira o critério de aceite que orienta os agentes. Na revisão, confiro se o sistema mantém uma única viagem com as duas datas.

[Explorar o exemplo de orquestração e executar o teste no navegador](https://viniciuslks7.github.io/#como-trabalho-com-ia)

## <img src="assets/perfil/marcas/projetos.png" width="26" height="26" alt=""> Projetos em destaque

<p align="center">
  <a href="https://viniciuslks7.github.io/#keel-demo"><img src="assets/perfil/destaques/keel.webp" width="335" alt="Keel. Abrir demo de transferência"></a>
  <a href="https://github.com/viniciuslks7/MediaForge"><img src="assets/perfil/destaques/mediaforge.webp" width="335" alt="MediaForge. Explorar o pipeline de imagens e OCR"></a>
</p>

**Keel** nasceu de uma pergunta simples. O que acontece se uma transferência for confirmada e o cliente reenviar a requisição? Modelei a carteira em TypeScript e PostgreSQL com lançamentos em partidas dobradas. A chave de idempotência permite repetir o envio sem duplicar o lançamento, e a documentação explica a ordem dos bloqueios no banco para lidar com transferências concorrentes. [Demo](https://viniciuslks7.github.io/#keel-demo) · [Decisão de arquitetura](https://github.com/viniciuslks7/Keel/blob/main/docs/adr/0004-idempotency-and-locking.md)

**MediaForge** separa o recebimento de arquivos do processamento de imagens e documentos. Desenhei o fluxo com RabbitMQ e workers em Go e Python para redimensionar imagens, gerar miniaturas e extrair texto por OCR. Cada tarefa pode ser acompanhada separadamente, e o Redis limita o volume de requisições por cliente na API. [Código e arquitetura](https://github.com/viniciuslks7/MediaForge)

### Dados, visualização e experiências interativas

<p align="center">
  <a href="https://github.com/viniciuslks7/Analytics-Dashboard"><img src="assets/perfil/demos/analytics.webp" width="205" alt="Analytics Dashboard. Ver o código do painel"></a>
  <a href="https://viniciuslks7.github.io/santuario-retsu/"><img src="assets/perfil/demos/retsu.webp" width="205" alt="Santuário Retsu. Explorar a expedição 3D"></a>
  <a href="https://viniciuslks7.github.io/auxilium-demo/"><img src="assets/perfil/demos/auxilium.webp" width="205" alt="Auxilium. Explorar a jornada de doação"></a>
</p>

- **[Analytics Dashboard](https://github.com/viniciuslks7/Analytics-Dashboard)** reúne indicadores de entrega. O gráfico compara tempos por bairro e pondera a média pelo número de pedidos. Uso Redis para guardar resultados de consultas repetidas, com expiração e retorno ao PostgreSQL quando o cache estiver indisponível.
- **[Santuário Retsu](https://viniciuslks7.github.io/santuario-retsu/)** é uma expedição 3D feita com Three.js e React Three Fiber. O visitante atravessa o deserto, descobre as histórias do clã e conhece suas lâminas. É onde exploro direção visual e narrativa interativa.
- **[Auxilium](https://viniciuslks7.github.io/auxilium-demo/)** nasceu como um projeto de equipe para aproximar doadores e pessoas que precisam de ajuda. Trabalhei na arquitetura e na modelagem do protótipo, e a demo mostra a jornada de doação com dados fictícios.

## <img src="assets/perfil/marcas/stack.png" width="26" height="26" alt=""> Ferramentas e tecnologias

**Agentes e IDE**

<img src="assets/perfil/stack/codex.png" height="30" alt="Codex"> <img src="assets/perfil/stack/claude-code.png" height="30" alt="Claude Code"> <img src="assets/perfil/stack/cursor.png" height="30" alt="Cursor"> <img src="assets/perfil/stack/mcp.png" height="30" alt="MCP">

**Backend**

<img src="assets/perfil/stack/typescript.png" height="30" alt="TypeScript"> <img src="assets/perfil/stack/nodejs.png" height="30" alt="Node.js"> <img src="assets/perfil/stack/python.png" height="30" alt="Python"> <img src="assets/perfil/stack/go.png" height="30" alt="Go">

**Dados e infraestrutura**

<img src="assets/perfil/stack/postgresql.png" height="30" alt="PostgreSQL"> <img src="assets/perfil/stack/redis.png" height="30" alt="Redis"> <img src="assets/perfil/stack/rabbitmq.png" height="30" alt="RabbitMQ"> <img src="assets/perfil/stack/docker.png" height="30" alt="Docker">

## <img src="assets/perfil/marcas/credenciais.png" width="26" height="26" alt=""> Credenciais

<p align="center">
  <a href="https://academy.claude.com/verify/47a9e4b717bec962966d016edd85991c"><img src="assets/perfil/credenciais/claude-101.webp" width="205" alt="Verificar Claude 101, badge de conclusão da Claude Academy"></a>
  <a href="https://www.credly.com/badges/921fdafd-06c5-4fa2-a63d-587eeabc2642/public_url"><img src="assets/perfil/credenciais/aws-cloud-quest.webp" width="205" alt="Verificar AWS Cloud Quest: Cloud Practitioner, badge de treinamento"></a>
  <a href="https://www.credly.com/badges/324ea9a7-d58e-4c96-b3c8-6c54e4eb2e94"><img src="assets/perfil/credenciais/microsoft-mie-expert.webp" width="205" alt="Verificar Microsoft Innovative Educator Expert 2025–2026"></a>
</p>

Tenho a certificação **AWS Certified Cloud Practitioner**, obtida por exame. No portfólio, reúno também as trilhas práticas, os cursos e os reconhecimentos ligados ao meu trabalho com educação. [Ver credenciais no portfólio](https://viniciuslks7.github.io/#credentials)
