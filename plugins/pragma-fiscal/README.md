# PRAGMA Fiscal para Claude

O plugin ensina o Claude a consultar o PRAGMA na hora certa, pedir os dados
necessários e apresentar fontes e cálculos com suas premissas.

## Instalar e conectar no Claude

1. No Claude, abra **Personalizar / Customize → Plugins**. No Cowork, entre
   primeiro na aba Cowork e abra Personalizar.
2. Use a opção de carregar um plugin personalizado e selecione o arquivo
   `pragma-fiscal.plugin` recebido. A disponibilidade depende das permissões
   da sua conta ou organização.
3. Ative o plugin. Na área de conectores, conecte o PRAGMA e conclua o login
   com **a sua conta PRAGMA**. Instalar o plugin não cria uma assinatura.
4. Abra uma conversa nova. Digite `/` ou use `+` para localizar as três skills.
   Você também pode fazer um dos pedidos abaixo em linguagem natural.

Os plugins estão disponíveis nos planos pagos do Claude. O conector remoto,
sem o pacote de skills, também está disponível no Claude Free (limitado a um
conector personalizado).

Se o conector não aparecer automaticamente, adicione um conector personalizado
com nome **PRAGMA Fiscal** e URL:

```text
https://pragma-mcp-publico-production.up.railway.app/mcp
```

Se já usa o conector `pragma-juris`, preserve a conexão existente. As skills
utilizam as ferramentas disponíveis mesmo quando o nome tem esse prefixo.
Instalar o plugin não exige trocar sua credencial nem cancelar a conexão.
Não forneça senha ou chave em mensagens ao Claude.

No **Claude Code 2.1.259 ou posterior**, o programa conecta uma única vez quando
o conector do plugin aponta para o mesmo endereço de um conector já configurado.
A configuração existente do usuário tem preferência. Nesse caso, aparecer
`pragma-juris` conectado, sem uma segunda conexão do plugin, é o comportamento
esperado. Novos usuários, sem conector anterior, autenticam o conector do plugin.
Essa regra é específica do Claude Code; no Claude/Cowork, confira os conectores
ativos na interface antes de cadastrar outra conexão.

No ChatGPT, mantenha o conector PRAGMA já cadastrado. O pacote
`pragma-fiscal.plugin` é distribuído para Claude, Desktop e Cowork e não foi
validado como pacote no ChatGPT. Para usar o conector em modo de desenvolvedor,
acesse **Settings → Security and login → Plugins**, habilite o modo de
desenvolvedor e informe a URL acima.

## O que pedir

- **Pesquisa tributária:** “Busque precedentes sobre crédito de ICMS de energia
  elétrica usada na indústria em Pernambuco e organize as fontes.”
- **Reforma por produto:** “Quero simular a reforma para este produto. Quais
  dados você precisa para comparar com a carga atual?”
- **Simular nota:** anexe um DANFE ou XML de NF-e e peça “Confira os itens e
  simule o IBS/CBS. Mostre o que não conseguir ler com segurança.”

Para escolher explicitamente no menu de skills:

- `/pragma-fiscal:pesquisa-tributaria`
- `/pragma-fiscal:reforma-produto`
- `/pragma-fiscal:simular-nota`

O acionamento automático depende do contexto da conversa. A seleção explícita
ajuda quando o Claude não reconhece o pedido.

## Limites e conta

O plugin e o conector utilizam a mesma conta e a mesma franquia PRAGMA. Cada
busca executada ou cálculo executado consome uma consulta; abrir o detalhe de
uma decisão e consultar estatísticas do acervo é grátis. Uma simulação de nota
conta como um cálculo, independentemente do número de itens dentro do limite.
As permissões e a contagem são sempre determinadas pelo servidor: o gratuito
tem pesquisa e simulações pontuais, o individual tem pesquisa, e as equipes
têm pesquisa e simulações. Confira assinatura e equipe em
https://pragmafiscal.com.br/conta.
Acesso ao Claude e acesso ao PRAGMA são serviços separados.

A simulação aceita os itens de **uma NF-e/DANFE, até 50 itens por chamada**.
Ela não processa SPED nem substitui a análise da operação inteira da empresa.
Dados incompletos ou ambíguos ficam pendentes, sem resultado inventado.

Arquivos anexados são lidos pelo Claude. Ao PRAGMA são enviados apenas os
campos dos itens necessários à simulação, sem CNPJ, razão social, chave,
número ou série da nota. Descrições e valores dos itens são enviados para
calcular; não confunda a exclusão dos identificadores com anonimização
garantida. Não envie documentos sigilosos sem autorização para uso no Claude.
O plugin não contém acervo, regras tributárias internas ou credenciais.

## Se algo não funcionar

- **Ferramenta ausente:** confira se o plugin e o conector estão ativos.
- **Sessão vencida:** reconecte sua conta na área de conectores.
- **Franquia esgotada:** consulte Minha conta; em equipe, procure o administrador.
- **Dados pendentes:** forneça somente os campos que a resposta indicar.
- **Serviço indisponível:** tente mais tarde. Uma resposta sem consulta efetiva
  não deve ser apresentada como resultado do PRAGMA.

## Atualizações e GitHub

O GitHub pode hospedar um catálogo do plugin e suas versões. Ele não executa
os cálculos: o serviço continua hospedado pelo PRAGMA. Para a instalação por
arquivo, instale a nova versão quando receber uma atualização. A instalação
por marketplace usa o mecanismo de atualização do Claude.

Orientações oficiais consultadas em 14/09/2026:
- [Plugins no Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)
- [Conectores personalizados](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- [Prioridade e conexão única no Claude Code](https://code.claude.com/docs/en/mcp#scope-hierarchy-and-precedence)
- [Plugins no ChatGPT](https://developers.openai.com/plugins/deploy/connect-chatgpt)
