# DakeBot — Remover Fundo

Extensão offline do DakeBot para remover o fundo de uma imagem selecionada no CorelDRAW 2022–2026.

## Uso

1. Instale o **DakeBot 1.6.0**.
2. No CorelDRAW, selecione exatamente uma imagem.
3. Execute a macro `RemoverFundoDireto`.
4. No primeiro uso, confirme a instalação do componente Base.

Depois da instalação, o processamento é feito inteiramente neste computador. A imagem não é enviada para a internet.

O perfil inicial é **Normal**. O perfil **Detalhes** possui um complemento separado, oferecido somente quando ele for escolhido em **Extensões**. O perfil **Com sombra** preserva sombras suaves em produtos e objetos.

## Instalação sem acesso ao GitHub

Baixe em outro computador o arquivo `.dakeaddon` da mesma versão junto de `release-manifest.json` e `release-manifest.sig`, mantenha os três na mesma pasta do pendrive e escolha **Extensões > Instalar por arquivo**. O DakeBot aceita apenas pacotes cujo manifesto, assinatura e inventário interno sejam válidos.

## Segurança e privacidade

- não requer administrador;
- não instala Python no sistema nem altera `PATH`;
- não cria serviço, porta local ou processo residente;
- inicia um worker somente durante o recorte e o encerra ao concluir;
- não registra imagens nem seu conteúdo nos diagnósticos;
- valida assinatura RSA-SHA256, SHA-256 dos pacotes e de cada arquivo interno.

Chave oficial: `dakebot-rf-2026-01`  
SHA-256 do arquivo de chave pública publicado: `5CAB562B7BBD951EB9FFB1DBBE85C2F0BD7F018B50FCE89DA1C851B0C9B32773`

## Downloads

Use sempre a seção **Releases** deste repositório. A publicação estável contém:

- pacote Base;
- complemento Detalhes;
- manifesto estável e assinatura destacada;
- lista SHA-256 e avisos de terceiros.

Os fontes privados do DakeBot não fazem parte deste repositório.

