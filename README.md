# YOS FÊNIX

Bot de WhatsApp modular, gratuito e configurável, com comandos de administração, mídia, jogos, utilidades, IA e conexão por QR Code ou código de pareamento.

## Identidade

O nome, a foto, as mensagens padrão, os menus, os comandos informativos e os créditos desta distribuição usam exclusivamente **YOS FÊNIX**.

## Instalação

```bash
npm install
npm start
```

Na primeira execução, escolha uma das opções de conexão apresentadas. A sessão é salva em `dados/database/qr-code` para permitir reconexão automática.

## Conexão

O bot oferece QR Code e código de pareamento. O código de pareamento deve ser usado com o número completo, incluindo o código do país, sem espaços ou símbolos. Sessões inválidas são removidas com segurança; quedas temporárias usam reconexão com atraso progressivo para evitar loops agressivos.

## Áudio do menu

A instalação inclui somente um áudio, enviado antes do menu quando habilitado:

> “Olá, chefia! YOS FÊNIX aqui. Está aqui o seu menu!”

O arquivo fica em `dados/midias/yos-fenix-menu.wav`, e sua configuração persistida fica em `dados/database/dono/menuAudio.json`.

## Comandos de configuração

O prefixo padrão é `#`. O menu principal pode ser consultado com `#menu`, e a apresentação da identidade com `#yosfenix`. Os demais comandos existentes permanecem disponíveis.

## Observações

Use uma versão do Node.js compatível com `>=20.0.0`, mantenha as credenciais fora de repositórios públicos e respeite as regras de uso do WhatsApp e dos serviços externos configurados.
