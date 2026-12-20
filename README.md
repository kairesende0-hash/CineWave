# Kairo — aplicativo iOS

Projeto independente de entretenimento para iOS, construído com React Native, Expo e TypeScript.

## Direção visual
- Interface escura e cinematográfica.
- Cabeçalho minimalista com marca Kairo e acesso à busca.
- Destaque com imagem grande.
- Barra inferior flutuante translúcida, inspirada no Liquid Glass.
- Ícone oficial será criado em conjunto na etapa final.

## Funcionalidades em desenvolvimento
- Catálogo e busca via TMDB (metadados e imagens).
- Detalhes de filmes e séries.
- Temporadas e episódios para séries.
- Lista pessoal local.
- Player preparado para fontes de mídia autorizadas.

## Configuração
1. Instale Node.js LTS.
2. Copie `.env.example` para `.env`.
3. Configure `EXPO_PUBLIC_TMDB_API_KEY` com sua própria chave TMDB.
4. Execute `npm install` e `npx expo start`.

## Estado
V0.3 — página de detalhes ampliada com metadados, sinopse, favoritos, trailer e temporadas/episódios. Ainda não houve typecheck, build iOS nem teste em iPhone. O IPA precisa ser compilado e assinado separadamente.
