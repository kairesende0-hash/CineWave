# Kairo — aplicativo iOS

Aplicativo independente de entretenimento para iOS, construído com React Native, Expo e TypeScript.

> **Estado:** V0.2 — identidade Kairo e primeira direção visual implementadas no código-fonte. Ainda não é uma versão pronta para produção e não existe IPA validado nesta etapa.

## Direção visual aprovada
- Nome do aplicativo: **Kairo**.
- Interface escura e cinematográfica.
- Cabeçalho minimalista com marca e acesso rápido à busca.
- Cartão de destaque com imagem de fundo e ação de detalhes.
- Barra inferior flutuante e translúcida, com blur via `expo-blur`, inspirada no conceito Liquid Glass.
- Ícone do aplicativo será criado do zero em conjunto, na etapa final.

## Base atual
- Home com catálogo TMDB e listas de títulos.
- Busca com debounce.
- Lista pessoal local via AsyncStorage.
- Páginas de detalhes e estrutura de player preparadas.
- Fontes de reprodução dependem de backend próprio e conteúdo autorizado.

## Tecnologias
- React Native / Expo / TypeScript
- Expo Router
- Expo Blur
- Expo Video
- AsyncStorage
- TMDB para metadados e imagens

## Configuração
1. Instale Node.js LTS.
2. Copie `.env.example` para `.env`.
3. Configure `EXPO_PUBLIC_TMDB_API_KEY` com uma chave própria do TMDB.
4. Execute `npm install` e `npx expo start`.
5. Para gerar IPA, configure EAS Build e credenciais Apple Developer.

## Limitações e validação
- O código-fonte foi atualizado, mas o typecheck e testes em dispositivo iOS ainda não foram executados.
- A barra de navegação usa blur nativo; intensidade e aparência variam por versão do iOS e aparelho.
- TMDB fornece metadados e imagens, não direitos de reprodução.
- Não há backend de autenticação, perfis ou streaming pronto.
- O IPA precisa ser compilado e assinado; o arquivo IPA de referência não é tratado como projeto-fonte editável.

## Roadmap
1. Finalizar estrutura visual e navegação.
2. Completar catálogo, pesquisa e detalhes.
3. Implementar contas, perfis e sincronização.
4. Integrar reprodução com fontes licenciadas.
5. Testar, corrigir e gerar IPA de distribuição.
6. Criar o ícone oficial do Kairo.
