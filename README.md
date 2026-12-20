# Kairo — aplicativo iOS

Aplicativo independente de entretenimento para iOS, feito com React Native, Expo e TypeScript.

## Identidade visual
- Interface escura e cinematográfica.
- Cabeçalho minimalista com acesso à busca.
- Barra inferior flutuante translúcida, inspirada no Liquid Glass.
- Ícone oficial será criado em conjunto na etapa final.

## Funcionalidades na base V0.4
- Catálogo e busca via TMDB (metadados e imagens).
- Página de detalhes, sinopse, avaliação e trailer.
- Temporadas e episódios para séries.
- Lista pessoal local.
- Player preparado para fontes fornecidas por backend próprio e autorizado.

## Preparação de build iOS
Consulte [BUILD-IOS.md](./BUILD-IOS.md) para as etapas no Windows, verificação, vinculação ao Expo, registro do iPhone e geração de IPA Ad Hoc.

## Estado V0.4
- Corrigidos pesos de fonte fora do conjunto tipado do React Native.
- Corrigida referência de estilo inexistente na página de detalhes.
- Configurados perfis EAS para preview interno e produção.
- JSONs e sintaxe TS/TSX passaram em verificações estáticas.
- Typecheck integral, Expo Doctor, bundle iOS e IPA ainda pendentes: as dependências npm não puderam ser baixadas neste ambiente, e são necessárias autenticação Expo e credenciais Apple para assinatura.
- O código-fonte completo desta versão está no pacote ZIP entregue nesta etapa; a sincronização de todos os arquivos de implementação para o repositório GitHub ainda precisa ser concluída.

## Direitos e segurança
TMDB fornece metadados e imagens, não direitos de reprodução. O backend deve fornecer apenas fontes legalmente autorizadas. Não coloque segredos privados ou credenciais no app/repositório.