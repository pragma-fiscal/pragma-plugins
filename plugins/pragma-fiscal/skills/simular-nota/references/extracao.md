# Extração de itens de NF-e/DANFE

Prefira estrutura à inferência. Em XML de NF-e, reconheça o documento e seus
namespaces antes de percorrer `det/prod`. Se houver recursos de execução de
código, use um parser XML com entidades externas e acesso à rede desabilitados;
nunca execute conteúdo do arquivo. Não confunda elementos de documentos
distintos com NF-e por terem campos parecidos.

| Campo do item PRAGMA | Origem comum no XML NF-e |
|---|---|
| `numero_item` | atributo `nItem` de `det` |
| `descricao` | `prod/xProd` |
| `ncm` | `prod/NCM`, como texto para preservar zeros |
| `cfop` | `prod/CFOP` |
| `quantidade` | `prod/qCom` |
| `unidade` | `prod/uCom` |
| `valor_unitario` | `prod/vUnCom` |
| `valor_total` | `prod/vProd` |

Campos opcionais por item: `aliquota_icms`, `aliquota_pis_cofins`,
`aliquota_pis`, `aliquota_cofins`, `aliquota_iss`, `confianca_extracao` e
`campos_incertos`. Use o esquema da ferramenta para os tipos vigentes.

Para os percentuais atuais, examine o grupo tributário efetivamente presente
em `det/imposto`. `pICMS`, `pPIS` e `pCOFINS` são percentuais, quando existentes.
Divida o percentual informado por 100 ao montar o argumento. Campos de valor
monetário e tributos por unidade não são percentuais. Não transforme ICMS-ST
ou percentual de crédito do Simples em alíquota própria atual. Quando o grupo
exigir interpretação que não esteja confirmada, deixe a premissa pendente.

Envie PIS e COFINS separados quando ambos forem conhecidos no XML; não envie
simultaneamente um combinado conflitante. A ausência de um componente não
significa alíquota zero. Não invente carga atual para produzir comparação.

Em PDF/imagem, confira cabeçalhos das colunas, separadores decimal/milhar e
unidade comercial. Não misture total geral da nota com total do produto, nem
quantidade tributável com preço por unidade comercial. Divergência entre
quantidade, preço e total deve ser identificada, não corrigida por suposição.

Use a confiança `baixa` e os nomes dos campos afetados em `campos_incertos`
quando a leitura não for segura. Valores indisponíveis ficam ausentes/nulos,
preservando a linha para que seja apresentada como pendente. Na imagem
ilegível, peça a versão legível ou o XML ao usuário pelo próprio chat.

Não copie cabeçalhos identificadores da nota para os argumentos. Reveja o
objeto antes da chamada para remover CNPJ, razão social, chave de acesso,
número e série. Inclua apenas as linhas fiscais necessárias ao pedido.
