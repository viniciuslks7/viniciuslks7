# Vinícius Oliveira

**Software Engineering · Agentes de IA, backend e automação**

<p>
  <a href="https://viniciuslks7.github.io/"><img src="assets/perfil/navegacao/portfolio.png" height="34" alt="Abrir portfólio"></a>
  <a href="https://www.linkedin.com/in/vinicius-oliveira-72698a1ab/"><img src="assets/perfil/navegacao/linkedin.png" height="34" alt="Abrir LinkedIn"></a>
  <a href="https://viniciuslks7.github.io/assets/cv/vinicius-oliveira-pt-br.pdf"><img src="assets/perfil/navegacao/curriculo-pt-br.png" height="34" alt="Currículo PT-BR"></a>
  <a href="https://viniciuslks7.github.io/assets/cv/vinicius-oliveira-en.pdf"><img src="assets/perfil/navegacao/resume-en.png" height="34" alt="RESUME EN"></a>
</p>

![Inuyasha em uma gravura de montanhas, pinheiros e sol vermelho](assets/inuyasha-banner.webp)

## <img src="assets/perfil/marcas/origem.png" width="26" height="26" alt=""> Sobre mim

> Não importa o problema, eu resolvo.

```yaml
base: Fernandópolis, SP
atuação: Software Engineer
foco: Orquestração de agentes de IA
```

Na **Ciplafe Móveis**, desenvolvo sistemas internos e automatizo rotinas da operação industrial. Gosto de entender primeiro como a equipe trabalha, onde as informações se perdem e quais etapas precisam continuar funcionando mesmo se uma integração ficar indisponível. Levo essas respostas para a modelagem, a implementação e os testes.

Antes, no **SESI**, desenvolvi sistemas educacionais em Python, automatizei tarefas administrativas e de servidores Linux e Windows e apoiei professores no uso de IA no ensino. Fora do trabalho, gosto de explorar visualização 3D e referências de mangá e gravura japonesa. É daí que vem o Inuyasha no topo do perfil.

## <img src="assets/perfil/marcas/agentes.png" width="26" height="26" alt=""> Como trabalho com agentes de IA

Crio e orquestro **agentes de IA** com Codex e Claude Code e uso Cursor como IDE. Começo pela especificação e pelo critério de aceite. Depois, separo investigação, implementação e revisão em tarefas com escopo próprio. Integro as mudanças e confiro o resultado com testes que reproduzem as regras do sistema.

<picture>
  <source media="(max-width: 940px) and (prefers-reduced-motion: reduce)" srcset="assets/perfil/metodo/orquestracao-mobile.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/perfil/metodo/orquestracao.webp">
  <source media="(max-width: 940px)" srcset="assets/perfil/metodo/orquestracao-mobile-etapas.webp">
  <img src="assets/perfil/metodo/orquestracao-etapas.webp" width="900" alt="Fluxo de orquestração. Defino escopo e critérios de aceite, delego investigação, implementação e revisão, e integro e testo a entrega. Se a validação aponta ajustes, volto à implementação.">
</picture>

[Ver animação em tamanho maior](https://raw.githubusercontent.com/viniciuslks7/viniciuslks7/main/assets/perfil/metodo/orquestracao-etapas.webp)

Uso `AGENTS.md` e `CLAUDE.md` para registrar as convenções do repositório, os limites da mudança e os comandos de validação. Transformo procedimentos recorrentes em *skills* e uso MCP para conectar os agentes às ferramentas e fontes de dados da tarefa.

Um caso da portaria mostra o papel do *Spec-Driven Development*. Se um veículo sai às **23h58** e volta às **00h07**, o teste precisa mostrar que o sistema fecha a viagem iniciada no dia anterior e preserva o horário de saída. Defino esse comportamento antes de delegar a implementação e uso o mesmo cenário na revisão.

## <img src="assets/perfil/marcas/stack.png" width="26" height="26" alt=""> Stack e práticas de engenharia

### Agentes, especificação e revisão

<img src="assets/perfil/stack/codex.png" height="30" alt="Codex"> <img src="assets/perfil/stack/claude-code.png" height="30" alt="Claude Code"> <img src="assets/perfil/stack/cursor.png" height="30" alt="Cursor"> <img src="assets/perfil/stack/mcp.png" height="30" alt="MCP"> <img src="assets/perfil/stack/git.png" height="30" alt="Git">

Preparo o ambiente de trabalho dos agentes com instruções versionadas, ferramentas e acesso ao contexto da tarefa. Os critérios de aceite guiam a revisão, e os testes registram o comportamento que a mudança precisa preservar.

### APIs, mensageria e processamento assíncrono

<img src="assets/perfil/stack/typescript.png" height="30" alt="TypeScript"> <img src="assets/perfil/stack/nodejs.png" height="30" alt="Node.js"> <img src="assets/perfil/stack/fastify.png" height="30" alt="Fastify"> <img src="assets/perfil/stack/python.png" height="30" alt="Python"> <img src="assets/perfil/stack/fastapi.png" height="30" alt="FastAPI"> <img src="assets/perfil/stack/go.png" height="30" alt="Go"> <img src="assets/perfil/stack/rabbitmq.png" height="30" alt="RabbitMQ">

Desenvolvo APIs em TypeScript e Python. Em um fluxo de imagens e OCR, separei o recebimento de arquivos do processamento e distribuí as tarefas entre workers em Go e Python via RabbitMQ. O fluxo registra o estado de cada tarefa, limita o número de tentativas e encaminha falhas recorrentes para uma fila separada.

### Dados, integridade e desempenho

<img src="assets/perfil/stack/postgresql.png" height="30" alt="PostgreSQL"> <img src="assets/perfil/stack/sqlite.png" height="30" alt="SQLite"> <img src="assets/perfil/stack/sql-server.png" height="30" alt="SQL Server"> <img src="assets/perfil/stack/redis.png" height="30" alt="Redis">

Modelei transações e chaves de idempotência para que o reenvio de uma transferência preserve o lançamento original. Em consultas analíticas, uso Redis com expiração e retorno ao PostgreSQL quando o cache está indisponível. Na portaria, mantive o registro no SQLite local e o SQL Server como espelho de consulta e auditoria. Assim, o balcão continua atendendo durante uma indisponibilidade do espelho.

### ERP, integrações e rastreabilidade

<img src="assets/perfil/stack/protheus.png" height="30" alt="TOTVS Protheus"> <img src="assets/perfil/stack/advpl-tlpp.png" height="30" alt="ADVPL e TLPP">

Mantenho rotinas e integrações do Protheus, migro bases e atualizo dados entre ambientes. Na central de atualizações, associei cada execução ao ambiente, ao pacote e ao operador. O histórico permite conferir o que foi feito, retomar a operação e investigar falhas.

### Infraestrutura, entrega e observabilidade

<img src="assets/perfil/stack/linux.png" height="30" alt="Linux"> <img src="assets/perfil/stack/windows.png" height="30" alt="Windows"> <img src="assets/perfil/stack/docker.png" height="30" alt="Docker"> <img src="assets/perfil/stack/github-actions.png" height="30" alt="GitHub Actions"> <img src="assets/perfil/stack/kubernetes.png" height="30" alt="Kubernetes"> <img src="assets/perfil/stack/prometheus.png" height="30" alt="Prometheus">

Automatizo manutenção em Linux e Windows e uso Docker e GitHub Actions para empacotar aplicações e executar verificações. Em um projeto de processamento distribuído, documentei a implantação com Kubernetes e usei métricas do RabbitMQ no Prometheus para acompanhar o tamanho das filas. Na Ciplafe, desenvolvi uma central para atualizar Claude, Node.js e Python e conferir as conexões MCP por estação.

## <img src="assets/perfil/marcas/credenciais.png" width="26" height="26" alt=""> Certificações e formação

<p align="center">
  <img src="assets/perfil/credenciais/aws-certified.webp" width="295" alt="AWS Certified Cloud Practitioner, certificação obtida por exame">
  <a href="https://academy.claude.com/verify/47a9e4b717bec962966d016edd85991c"><img src="assets/perfil/credenciais/claude-101-destaque.webp" width="295" alt="Verificar Claude 101, badge de conclusão da Claude Academy (Anthropic)"></a>
</p>

**AWS Certified Cloud Practitioner** é a certificação que obtive por exame. No **Claude 101**, estudei como estruturar instruções, organizar o contexto de um projeto e criar artefatos com o Claude.

### Cloud, redes e educação

<p align="center">
  <a href="https://www.credly.com/badges/db3f3724-9e29-435f-8859-d6d189e6cbdd"><img src="assets/perfil/credenciais/aws-serverless.webp" width="188" alt="Verificar AWS Knowledge: Serverless, badge de treinamento"></a>
  <a href="https://www.credly.com/badges/921fdafd-06c5-4fa2-a63d-587eeabc2642/public_url"><img src="assets/perfil/credenciais/aws-cloud-quest.webp" width="188" alt="Verificar AWS Cloud Quest: Cloud Practitioner, badge de treinamento"></a>
  <a href="https://www.credly.com/badges/d9a5a5e4-e0e9-43bb-9ac9-63b091f1b527"><img src="assets/perfil/credenciais/cisco-network-defense.webp" width="188" alt="Verificar Network Defense, credencial de estudante da Cisco Networking Academy"></a>
  <a href="https://www.credly.com/badges/324ea9a7-d58e-4c96-b3c8-6c54e4eb2e94"><img src="assets/perfil/credenciais/microsoft-mie-expert.webp" width="188" alt="Verificar Microsoft Innovative Educator Expert 2025–2026"></a>
</p>

<details>
  <summary>Outras credenciais verificáveis</summary>

- **AWS.** [Cloud Essentials](https://www.credly.com/badges/4106ffb6-2ac8-4dce-97a3-5369fa3981fd) e [Amazon Braket](https://www.credly.com/badges/c05f92e0-4dbe-48a8-a2b7-670df772e703).
- **Cisco Networking Academy.** [Endpoint Security](https://www.credly.com/badges/0793859e-4dbb-4af1-98cf-6b48c6507e4b) e [Networking Basics](https://www.credly.com/badges/05dd8fba-799b-45c3-8dfd-a22c2349b2b7).
- **Oracle, edição 2023.** [OCI Foundations](https://catalog-education.oracle.com/ords/certview/sharebadge?id=F85043432294C78FD1BE13EE826D50FB57D2B6F8434C5FEBDA0BA0E70744B530) e [Cloud Data Management Foundations](https://catalog-education.oracle.com/ords/certview/sharebadge?id=2964B215E6919B906F493A29741D4E9C5D2D161A24352BC4995B9259EA760472).

</details>

[Ver o catálogo de credenciais no portfólio](https://viniciuslks7.github.io/#credentials)
