# Marketplace PRAGMA Fiscal

Plugin para pesquisar jurisprudência tributária e simular IBS/CBS no Claude com sua conta PRAGMA.

## Instalar no Claude

1. Abra **Personalizar → Plugins**.
2. Em **Plugins pessoais**, clique em **+ → Adicionar marketplace → Adicionar de um repositório**.
3. Cole `https://github.com/pragma-fiscal/pragma-plugins`.
4. Selecione **pragma-fiscal** no marketplace **pragma** e clique em **Instalar**.
5. Ative o plugin. Se solicitado, conecte o PRAGMA com a mesma conta que já utiliza.

No Cowork, abra primeiro a aba Cowork. Plugins exigem um plano pago do Claude, independente do plano PRAGMA. As opções podem variar conforme as regras da sua organização.

Já usa o conector PRAGMA? Mantenha sua conexão e conta. Não há nova assinatura para instalar o plugin.

## Claude Code

```text
/plugin marketplace add pragma-fiscal/pragma-plugins
/plugin install pragma-fiscal@pragma
```

## Recursos e acesso

- Pesquisa tributária com fontes e leitura de entendimentos.
- Cálculo da Reforma por produto e simulação de até 50 itens de uma nota, conforme o plano.
- Cada busca ou cálculo executado consome uma consulta. Detalhes e estatísticas não consomem franquia.
- O Individual oferece jurisprudência. Equipes têm também as simulações públicas; o gratuito mantém sua experimentação atual.

O plugin contém instruções e o endereço do conector remoto. O motor, o acervo completo, as credenciais e os controles de assinatura ficam no servidor PRAGMA. Não processa SPED pelo conector público.

[Guia de instalação e alternativa por arquivo](https://pragmafiscal.com.br/conectar) · [Planos](https://pragmafiscal.com.br/planos)

## Atualizações

Atualize o marketplace no Claude quando houver uma nova versão. Este catálogo distribui o plugin 0.1.2, idêntico ao arquivo disponibilizado pelo site.

PRAGMA Fiscal é um serviço independente, sem vínculo com a Anthropic ou com a Receita Federal. Este repositório contém apenas o material destinado à distribuição do plugin.
