# Conectar o Elden 1.2

O acesso ao Elden exige uma conta gratuita e autorização OAuth. O plano Grátis é permanente, sem cartão, e utiliza exclusivamente Elden 1.2 Flash. Nos planos pagos, você também pode usar Elden 1.2 Normal para máxima precisão.

## Passo a passo

1. Crie a conta em [elden.com.br/criar-conta](https://elden.com.br/criar-conta), usando Google ou link por e-mail.
2. No aplicativo da sua IA, abra a área de conectores MCP remotos e adicione `https://elden.com.br/mcp`.
3. Conclua a autorização OAuth na página do Elden, conferindo a conta utilizada.
4. Peça à IA para chamar `contexto_ler` no primeiro contato e pesquisar um tema com `pesquisa_juridica`.

Claude, ChatGPT, Gemini, Cursor e outros clientes podem oferecer conectores MCP. Os menus e a disponibilidade variam por aplicativo, plano e ambiente. Se a opção não aparecer, confira a documentação do seu cliente; a assinatura da IA é independente do Elden.

## Configuração de cliente

O arquivo [mcp.json](mcp.json) contém a URL do conector. A configuração não substitui o login: o cliente precisa suportar autorização OAuth para serviços MCP remotos.

```json
{
  "mcpServers": {
    "elden": {
      "type": "streamable-http",
      "url": "https://elden.com.br/mcp"
    }
  }
}
```

## O que a IA encontra

A superfície pública oferece `pesquisa_juridica`, `buscar_fundamentacao`, `contexto_ler` e `contexto_gravar`. Use Normal para máxima precisão nos planos pagos ou Flash para triagem rápida. As cotas são dinâmicas, em janelas móveis de 5 horas e 7 dias; Flash consome metade da capacidade do Normal para a mesma consulta.

Consulte [Cobertura](https://elden.com.br/cobertura) para os 62 tribunais, os recortes temporais, os 100 diplomas federais com 12.310 artigos e os 5.484 enunciados oficiais. DJEN é coletado diariamente; Planalto e súmulas/temas passam por ressincronização periódica.

## Se a conexão falhar

Confirme que a autorização OAuth foi concluída com a conta correta. Se necessário, reconecte pelo aplicativo. Não envie senhas ou credenciais em conversas. Suporte: contato@elden.com.br.

[Planos](PLANOS.md) · [Privacidade](https://elden.com.br/privacidade) · [Site](https://elden.com.br/)
