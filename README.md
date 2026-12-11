# Attento — Portal de Gestão

Projeto acadêmico de front-end desenvolvido pelo **Squad 32**, na disciplina **Residência I da Universidade Tiradentes — SE**.

**Documentação atualizada em 11/12/2026.**

## Sumário

- [Descrição e objetivo](#descrição-e-objetivo)
- [Funcionalidades](#funcionalidades)
- [Tecnologias e estrutura](#tecnologias-e-estrutura)
- [Recriando o ambiente](#recriando-o-ambiente)
- [Configuração da inteligência artificial (Gemini)](#configuração-da-inteligência-artificial-gemini)
- [Solução de problemas](#solução-de-problemas)
- [Limitações definidas para esta versão](#limitações-definidas-para-esta-versão)
- [Conferência sugerida antes da apresentação](#conferência-sugerida-antes-da-apresentação)

## Descrição e objetivo

O Attento é um protótipo de portal administrativo para um espaço de atendimento em saúde mental. Sua proposta é reunir a gestão das unidades, a situação e a agenda das salas, o acompanhamento de recebimentos e os produtos e consumos de uma conveniência, com uma assistente virtual (Maria) que orienta o uso do portal.

O objetivo acadêmico é demonstrar a construção de interfaces com HTML, CSS e JavaScript, a organização de informações, a implementação de interações de uso cotidiano e a integração com um serviço de IA generativa. A versão atual permite experimentar os fluxos de navegação e gestão com dados de exemplo, sem depender de um servidor de aplicação ou banco de dados.

## Funcionalidades

| Página ou recurso | Comportamento implementado |
|---|---|
| Login | Campos obrigatórios, botão para mostrar/ocultar senha e recuperação com orientação para contatar o administrador. O envio abre o dashboard. |
| Dashboard | Indicadores calculados a partir das fontes compartilhadas, situação das oito salas e links para pagamentos, disponibilidade e alertas de estoque. O valor recebido considera todo o período dos registros. |
| Unidades | Fotos, contagens por status, busca e ordenação. O link de cada unidade abre Salas com o filtro correspondente aplicado. |
| Salas | Busca, filtros por unidade e status, ordenação, contagem de resultados, detalhes e edição das salas. |
| Calendário semanal (Salas) | Grade de segunda a sábado por sala, com navegação entre semanas e filtros de unidade e faixa de horário. Clicar no quadrado (sala × dia) abre a nova reserva, com profissional escolhido entre os cadastrados, horários sugeridos e bloqueio de choque (sala ou profissional). Reservas adicionadas ou removidas só valem depois de **Salvar alterações** e ficam no `localStorage`. Os cards de Salas seguem as reservas salvas (Ocupada, Reservada ou Disponível); a edição da sala só bloqueia ou libera. |
| Financeiro | Pagamentos de exemplo, resumo de valores, situação calculada, filtros por profissional, unidade, status e vencimento, ordenação e exportação CSV dos registros exibidos. |
| Conveniência | Produtos exibidos em tabela; cadastro, edição e exclusão de produtos; controle de estoque; registro e exclusão de consumos; filtros, ordenação e indicadores. Cada consumo guarda o preço praticado no momento do registro. |
| Assistente Maria (chat) | Botão flutuante nas páginas internas. As respostas vêm da API do Google Gemini e exigem o `config.js` ([veja a configuração](#configuração-da-inteligência-artificial-gemini)). Responde apenas sobre o portal. |
| Sidebar | Navegação com ícones, recolhimento no desktop e menu sobreposto no celular. |
| Aparência | Temas claro e escuro, com preferência guardada no navegador quando o armazenamento estiver disponível. |
| Usuário | Modal de consulta com nome, foto e perfil nas páginas internas. Nome e foto podem ser alterados em Configurações. |
| Configurações | Tema claro, escuro ou automático; edição de nome e foto; restauração de salas ou Conveniência; geração local de chamado de suporte. |
| Feedback e modais | Confirmações de ações, erros próximos aos formulários, fechamento de diálogos por botão, Esc ou clique fora e retorno de foco. |

Em Configurações, nome, foto e tema só são aplicados ao clicar em **Salvar alterações**. Fechar com alterações pendentes exige confirmar o descarte. A mesma proteção se aplica ao formulário do chamado antes de sua exportação.

A foto aceita JPG, PNG ou WebP de até 2 MB e é redimensionada para até 256 px. Remover a foto restaura a exibição das iniciais. O tema automático acompanha a preferência do dispositivo e é compartilhado com o atalho da sidebar.

As restaurações são independentes: **Restaurar salas** remove as edições locais das oito salas; **Restaurar Conveniência** reinicia produtos, estoques e consumos da sessão. Ambas pedem confirmação e recarregam a página. Elas preservam o perfil do usuário e as preferências de aparência.

Os filtros por data começam recolhidos. O resumo do período continua visível quando os campos estão fechados. Os intervalos incluem a data inicial e a final. No Financeiro, o período se refere ao **vencimento**; na Conveniência, à **data do consumo**.

Um pagamento sem quitação é marcado como **Em atraso** quando seu vencimento é anterior à data atual do navegador. No dia do vencimento, ele permanece **Pendente**. Os registros quitados permanecem **Pagos**.

### Unidades e salas

| Unidade | Salas iniciais |
|---|---|
| Jardim Europa | Onda, Areia, Brisa, Mar e Estrela |
| Horizonte Jardins | Duna, Maré e Costa |

Os identificadores internos das salas permanecem estáveis mesmo quando seus nomes são editados. O Financeiro usa esses identificadores para exibir o nome e a unidade atuais. A leitura de dados locais antigos também atualiza os nomes da versão anterior, preservando as edições feitas depois dessa migração.

## Tecnologias e estrutura

O projeto usa **HTML, CSS e JavaScript puros**, sem framework, processo de compilação ou dependências a instalar (não há `package.json`). Os ícones das páginas são SVG ou emojis locais; apenas Unidades usa o Font Awesome por CDN. O chat usa a **API REST do Google Gemini** (`generateContent`), chamada diretamente do navegador com `fetch`.

| Arquivo ou pasta | Responsabilidade |
|---|---|
| `index.html` | Tela de login e aviso de recuperação de senha. |
| `dashboard.html` | Estrutura do painel e de seus indicadores. |
| `unidades.html` | Cards das unidades e links para salas filtradas. |
| `salas.html` | Listagem, filtros, detalhes, edição e calendário semanal das salas. |
| `financeiro.html` | Resumo, filtros e tabela de pagamentos. |
| `conveniencia.html` | Tabela de produtos, estoque, consumos e formulários. |
| `script.js` | Dados iniciais, funções compartilhadas, lógica de cada módulo e integração com o Gemini. |
| `style.css` | Estilos compartilhados e estilos agrupados por recurso ou página. |
| `config.example.js` | Modelo da configuração da IA (sem chave real). Pode ser versionado. |
| `config.js` | Configuração local com a chave do Gemini. **Não deve ser versionado.** |
| `assets/` | Fotografias das unidades, logos e ícones. |
| `prompts.md` | Registro de prompts usados durante o desenvolvimento. |

### Organização do JavaScript e do CSS

Os dois arquivos começam pelos **componentes compartilhados**. Depois, o código é agrupado em **Sidebar e aparência**, **Configurações**, **Login**, **Unidades**, **Dashboard**, **Salas**, **Financeiro**, **Conveniência** e **Chat**. No JavaScript, a inicialização do portal e a exposição de funções para testes ficam no final.

No CSS, os ajustes de responsividade e de modo escuro ficam junto da categoria à qual pertencem. Regras que atendem a várias páginas permanecem no grupo compartilhado. O índice no início do CSS orienta a leitura.

## Recriando o ambiente

### Pré-requisitos

| Requisito | Uso | Obrigatório? |
|---|---|---|
| Navegador moderno (Chrome, Edge, Firefox ou Safari atualizados) | Executar o portal | Sim |
| Git | Clonar o repositório | Recomendado (ou baixe o ZIP pelo GitHub) |
| Servidor estático local: extensão **Live Server** do VS Code, **Python 3** ou **Node.js** | Servir os arquivos em `http://localhost` | Sim |
| Conta Google | Gerar a chave da API do Gemini | Somente para o chat |
| Conexão com a internet | Chat (Gemini) e ícones de Unidades (CDN) | Somente para esses recursos |

Não é necessário instalar dependências, executar backend nem configurar banco de dados.

### Passo a passo

1. **Clone o repositório** (ou baixe e extraia o ZIP):

   ```bash
   git clone https://github.com/Tanuki2187/Residencia1_Squad32_Unit20262.git
   cd Residencia1_Squad32_Unit20262
   ```

2. **Crie o arquivo de configuração da IA** a partir do modelo (detalhes na [próxima seção](#configuração-da-inteligência-artificial-gemini)):

   ```bash
   # Linux, macOS ou Git Bash
   cp config.example.js config.js
   ```

   ```powershell
   # Windows PowerShell
   Copy-Item config.example.js config.js
   ```

   Depois, abra o `config.js` e cole sua chave. Esta etapa pode ser pulada se você não for usar o chat.

3. **Inicie um servidor estático** na pasta que contém o `index.html`. Escolha uma opção:

   - **VS Code + Live Server:** clique com o botão direito em `index.html` → *Open with Live Server*.
   - **Python 3:**

     ```bash
     python -m http.server 8000
     ```

   - **Node.js:**

     ```bash
     npx serve -l 8000 .
     ```

4. **Acesse** [http://localhost:8000](http://localhost:8000) (ou o endereço indicado pelo Live Server). Preencha qualquer usuário e senha para entrar — não há autenticação real.

> **Por que um servidor local?** Abrir o `index.html` direto pelo explorador de arquivos (`file://`) pode separar o armazenamento de cada página e bloquear o carregamento dinâmico do `config.js`. Com um servidor, todas as páginas compartilham a mesma origem e o mesmo `localStorage`.

## Configuração da inteligência artificial (Gemini)

A assistente **Maria** é o único recurso que usa IA. Ela envia as perguntas para o modelo do **Google Gemini** pela API `https://generativelanguage.googleapis.com/v1beta/models/<modelo>:generateContent`, autenticando com o cabeçalho `x-goog-api-key`. Todo o restante do portal funciona sem essa configuração.

### Variáveis de configuração

Como o projeto é um site estático executado no navegador, ele **não lê variáveis de ambiente do sistema operacional nem arquivos `.env`**. A configuração fica no objeto global `window.ATTENTO_CONFIG`, definido no arquivo `config.js`, que é carregado sob demanda quando a primeira mensagem é enviada no chat.

| Variável | Obrigatória | Valor padrão | Descrição |
|---|---|---|---|
| `GEMINI_API_KEY` | Sim (para o chat) | — | Chave da API do Gemini gerada no Google AI Studio. |
| `GEMINI_MODELO` | Não | `gemini-flash-latest` | Nome do modelo usado. Pode ser trocado por outro modelo disponível no AI Studio (por exemplo, `gemini-2.5-flash`). |

### 1. Gerar a chave da API

1. Acesse [https://aistudio.google.com/apikey](https://aistudio.google.com/apikey) e entre com uma conta Google.
2. Clique em **Create API key** e selecione (ou crie) um projeto do Google Cloud.
3. Copie a chave gerada. O nível gratuito é suficiente para demonstrações, mas tem limite de requisições por minuto.

### 2. Criar o `config.js`

Copie `config.example.js` para `config.js` (mesma pasta do `index.html`) e substitua `COLE_SUA_CHAVE_AQUI` pela sua chave:

```js
window.ATTENTO_CONFIG = {
  GEMINI_API_KEY: 'sua-chave-aqui',
  GEMINI_MODELO: 'gemini-flash-latest',
};
```

Recarregue a página e envie uma mensagem para a Maria para confirmar que a resposta chega.

### 3. (Opcional) Gerar o `config.js` a partir de variáveis de ambiente

Para não editar o arquivo à mão — por exemplo, em uma máquina de demonstração ou em um pipeline de publicação —, defina as variáveis de ambiente e gere o `config.js` com um dos comandos abaixo:

```bash
# Linux, macOS ou Git Bash
export GEMINI_API_KEY="sua-chave-aqui"
export GEMINI_MODELO="gemini-flash-latest"   # opcional

cat > config.js <<EOF
window.ATTENTO_CONFIG = {
  GEMINI_API_KEY: '${GEMINI_API_KEY}',
  GEMINI_MODELO: '${GEMINI_MODELO:-gemini-flash-latest}',
};
EOF
```

```powershell
# Windows PowerShell
$env:GEMINI_API_KEY = "sua-chave-aqui"
$env:GEMINI_MODELO  = "gemini-flash-latest"   # opcional

$modelo = if ($env:GEMINI_MODELO) { $env:GEMINI_MODELO } else { "gemini-flash-latest" }
@"
window.ATTENTO_CONFIG = {
  GEMINI_API_KEY: '$($env:GEMINI_API_KEY)',
  GEMINI_MODELO: '$modelo',
};
"@ | Set-Content -Encoding utf8 config.js
```

Em serviços de hospedagem (GitHub Actions, Netlify, Vercel etc.), cadastre `GEMINI_API_KEY` como **secret** do serviço e execute o mesmo comando como etapa de build antes de publicar. Lembre-se de que, mesmo assim, a chave fica exposta no site publicado (veja abaixo).

### Segurança da chave

- **Nunca envie o `config.js` com uma chave real ao GitHub.** Ele está listado no `.gitignore`, mas o arquivo **já foi versionado anteriormente** e, por isso, o Git continua acompanhando suas alterações. Para que o `.gitignore` passe a valer, remova-o do índice uma única vez (o arquivo local é mantido):

  ```bash
  git rm --cached config.js
  git commit -m "Remove config.js do versionamento"
  ```

  Antes de cada commit, confira com `git status` que o `config.js` não aparece.
- **A chave fica visível para quem abrir o site.** Como a chamada parte do navegador, qualquer pessoa pode lê-la nas ferramentas de desenvolvedor. Use uma chave exclusiva para testes, restrinja-a no [Google Cloud Console](https://console.cloud.google.com/apis/credentials) (restrição de *HTTP referrers* para o domínio do site e restrição de API para *Generative Language API*) e acompanhe a cota.
- Se uma chave for publicada por engano, **revogue-a imediatamente** no AI Studio e gere outra. Apagar o commit não basta, pois o histórico pode já ter sido copiado.
- Para uso real, a chamada ao Gemini deve passar por um backend (proxy) que guarde a chave em variável de ambiente do servidor — essa camada está fora do escopo deste protótipo.

### Comportamento da assistente

- A instrução de sistema (variável `chatInstrucao` em `script.js`) define a persona **Maria**: responde em português, em até quatro frases, apenas sobre o portal, sem inventar dados, sem orientação médica ou psicológica (indica o CVV — 188 — quando há sofrimento emocional) e pede que não sejam informados dados de pacientes.
- O histórico da conversa é reenviado a cada pergunta e existe apenas enquanto a página está aberta.
- A requisição é cancelada após 60 segundos sem resposta.
- O chat não aparece na tela de login.

## Solução de problemas

| Mensagem ou sintoma | Causa provável | Como resolver |
|---|---|---|
| "A chave do Gemini ainda não foi configurada" | `config.js` ausente, sem `GEMINI_API_KEY` ou ainda com `COLE_SUA_CHAVE_AQUI` | Crie/edite o `config.js` conforme a seção anterior e recarregue a página. |
| "O Gemini recusou a chave" (HTTP 400/403) | Chave inválida, copiada com espaços, revogada ou bloqueada pelas restrições de domínio | Copie a chave novamente; se houver restrição de *referrer*, inclua `http://localhost:8000/*`. |
| "O modelo do Gemini não foi encontrado" (HTTP 404) | `GEMINI_MODELO` com nome inexistente ou descontinuado | Use um modelo listado no AI Studio ou remova a linha para usar o padrão. |
| "Muitas perguntas em pouco tempo" (HTTP 429) | Limite do nível gratuito atingido | Aguarde um minuto e tente novamente. |
| "Não consegui me conectar" | Sem internet ou bloqueio de rede/extensão | Verifique a conexão e desative bloqueadores para o domínio da API. |
| Alterações não persistem entre páginas | Páginas abertas via `file://` ou armazenamento bloqueado | Use um servidor local e permita armazenamento do site. |
| Ícones de Unidades não aparecem | CDN do Font Awesome indisponível | Verifique a conexão; o restante do portal não é afetado. |

## Limitações definidas para esta versão

### Protótipo de front-end

- **Não existe autenticação real.** O login valida apenas o preenchimento exigido pelo HTML; não verifica credenciais, não cria sessão autenticada e não protege o acesso direto às páginas.
- A recuperação de senha apenas orienta a procurar o administrador. Não envia e-mail, não gera tokens e não altera senhas.
- O perfil representa um usuário local demonstrativo. Nome e foto podem ser editados, mas não há cadastro de contas nem controle efetivo de permissões. O papel Administrador continua fixo.
- O suporte técnico gera um arquivo TXT para download e encaminhamento manual. Não há envio automático, protocolo remoto ou acompanhamento de atendimento.
- Não há API própria, banco de dados, integração com pagamentos, conciliação, cobrança ou emissão de documentos fiscais. Os registros financeiros são exemplos de consulta e exportação.
- O calendário de salas e a verificação de choque de horários funcionam apenas no navegador atual. As reservas não são compartilhadas entre usuários ou dispositivos.
- A assistente não tem acesso aos dados do portal; ela apenas explica como usá-lo.

### Persistência local e conteúdo temporário

| Dados | Onde ficam | Limitação |
|---|---|---|
| Alterações das salas e reservas do calendário | `localStorage` | Permanecem ao recarregar e reabrir o portal no mesmo navegador e origem. Não são compartilhadas entre dispositivos e podem desaparecer se os dados do site forem apagados. |
| Nome e foto do usuário | `localStorage` | Disponíveis nas páginas internas do mesmo navegador e origem. A foto é reduzida antes de salvar; não é enviada a um servidor. |
| Preferências de tema e sidebar | `localStorage` | Dependem da permissão de armazenamento do navegador. |
| Produtos, estoques e consumos | `sessionStorage` | São mantidos durante a sessão da aba, inclusive na navegação entre páginas e no recarregamento. Não constituem armazenamento permanente. |
| Histórico do chat | Memória da página | É descartado ao navegar ou recarregar. As mensagens são enviadas ao Google para gerar as respostas. |
| Pagamentos iniciais | Código JavaScript | São dados de exemplo, sem edição ou persistência em um serviço externo. |
| Opções de desfazer exclusão | Memória da página | Permanecem enquanto a página estiver aberta e o aviso não for dispensado. |

Se o navegador impedir o armazenamento, as salas podem não ser salvas e a Conveniência pode funcionar somente enquanto a página permanecer aberta. Não há sincronização por servidor nem entre dispositivos.

### Validações e exclusões

- O consumo exige uma quantidade inteira positiva e não pode ultrapassar o estoque disponível.
- Produtos não aceitam estoque negativo ou fracionado, preço negativo ou nome duplicado no catálogo atual.
- Alterar o preço ou excluir um produto não recalcula o valor dos consumos anteriores.
- Desfazer um consumo pode ser impedido se o estoque necessário já tiver sido utilizado. Se o produto também tiver sido excluído, pode ser necessário restaurá-lo primeiro.

## Conferência sugerida antes da apresentação

- Confirmar que o `config.js` existe localmente, que a Maria responde e que o arquivo **não** aparece em `git status`.
- Navegar entre as páginas internas e conferir os totais do dashboard.
- Abrir cada unidade e verificar se Salas recebe o filtro correto.
- Criar e remover reservas no calendário, testar o bloqueio de choque e conferir o status dos cards de Salas.
- Editar uma sala e verificar sua apresentação em Unidades, Salas, Financeiro e Dashboard.
- Testar filtros, ordenação, intervalos de data e exportação CSV.
- Cadastrar, editar e excluir produtos e consumos; testar também o desfazer.
- Conferir os temas, os modais e o retorno de foco usando mouse e teclado.
- Verificar o login, a sidebar, o chat e as tabelas em celular e desktop, incluindo larguras de 320 px, 390 px e 768 px.

Esta versão foi preparada para demonstrar os fluxos acadêmicos definidos acima. A evolução para uso real exige implementar as camadas de autenticação, autorização, persistência, proteção da chave de IA e integração que ainda estão fora do escopo.
