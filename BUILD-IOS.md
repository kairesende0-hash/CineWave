# Preparar e instalar o Kairo no iPhone

O projeto está configurado para usar Expo Build (EAS) e compilar iOS na nuvem. O IPA ainda não foi produzido: é necessário vincular o projeto a uma conta Expo, configurar o catálogo e obter assinatura Apple válida.

## 1. No Windows

Instale Node.js 22 LTS, extraia o ZIP e abra o Prompt de Comando dentro da pasta do projeto:

```bat
npm install
npx expo-doctor
npm run typecheck
```

Corrija qualquer erro antes do build.

## 2. Vincular ao Expo

Crie/acesse uma conta Expo:

```bat
npx eas-cli login
npx eas-cli init
```

Crie um projeto Expo para o Kairo na sua conta. O comando vincula o projeto e grava extra.eas.projectId na configuração local.

## 3. Configurar o catálogo TMDB

Na página do projeto Expo, abra Environment variables e crie EXPO_PUBLIC_TMDB_API_KEY no ambiente preview com uma chave de API TMDB própria. Use visibilidade Plain text. Todo valor prefixado com EXPO_PUBLIC_ é incorporado ao app e pode ser lido no binário; não use esse prefixo para senhas ou chaves privadas.

## 4. Registrar o iPhone e configurar assinatura

Para distribuição interna iOS, registre o aparelho:

```bat
npx eas-cli device:create
```

Abra o link no próprio iPhone e siga as instruções para registrar o dispositivo. A build Ad Hoc só instala em aparelhos incluídos no perfil de provisionamento. É necessário Apple Developer Program ativo e alguém autorizado a criar certificados e perfis. Um responsável/Account Holder deve cuidar da configuração e manter as credenciais em segurança; não compartilhe senhas ou certificados no chat.

## 5. Gerar IPA de teste

Depois de vincular o projeto Expo, configurar a variável do TMDB, registrar o aparelho e concluir a assinatura Apple:

```bat
npx eas-cli build --platform ios --profile preview
```

O Expo compila o app em ambiente remoto macOS e disponibiliza uma página/link para instalar no aparelho registrado.

## O que a versão contém

- App identificado como Kairo (com.kairo.streaming).
- Home, busca e Minha Lista.
- Página de detalhes com metadados e sinopse.
- Temporadas e episódios para séries.
- Link de trailer quando disponível.
- Player preparado para URLs fornecidas por backend próprio com conteúdo autorizado.

Ainda não existe serviço de streaming nem autenticação implementados. Sem EXPO_PUBLIC_CATALOG_API apontando para backend próprio com fontes licenciadas, o player informa que nenhuma fonte está configurada. O ícone oficial continua reservado para a última etapa.