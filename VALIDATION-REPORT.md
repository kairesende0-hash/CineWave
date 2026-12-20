# Relatório de validação — Kairo iOS V0.4

Data: 20/12/2026

## Aprovado nesta sessão
- package.json, app.json, eas.json e tsconfig.json carregam como JSON válido.
- 11 arquivos .ts/.tsx passaram pela transpilação sintática do TypeScript.
- Pesos de fonte corrigidos.
- Referência de estilo inválida na tela de detalhes corrigida.
- Bundle ID iOS: com.kairo.streaming.
- Configuração EAS para preview interno e produção preparada.

## Ainda não verificado
- Typecheck completo: bloqueado porque as dependências npm não puderam ser baixadas; o ambiente não resolveu registry.npmjs.org.
- Expo Doctor e export iOS: não executados, pois os pacotes Expo não estão instalados.
- Compilação nativa e assinatura IPA: não executadas. É necessária compilação iOS remota e credenciais de assinatura Apple.
- Instalação no iPhone: depende de build Ad Hoc assinada e dispositivo registrado.

## Dependências externas para gerar o primeiro IPA
1. Conta Expo e projeto EAS vinculado (eas init).
2. Chave TMDB no ambiente preview para o catálogo aparecer.
3. Apple Developer Program ativo, credenciais de assinatura válidas e UDID do iPhone registrado.

Nenhuma senha, chave privada ou certificado foi incluído no pacote ou no repositório.