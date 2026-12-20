# CineWave iOS

Aplicativo de entretenimento para iOS em desenvolvimento, construído com React Native, Expo e TypeScript.

> **Estado atual:** V1 — estrutura inicial criada. Esta base ainda não representa um serviço de streaming pronto para produção. Backend, autenticação real, fontes de reprodução autorizadas, testes em dispositivos iOS e distribuição ainda estão em desenvolvimento.

## Objetivo

Criar uma experiência iOS para descoberta e acompanhamento de filmes e séries, com catálogo, pesquisa, páginas de detalhes, lista pessoal e reprodução de conteúdo disponibilizado por fontes devidamente autorizadas.

## V1 — Escopo inicial

- Navegação principal por abas.
- Tela inicial com catálogo.
- Pesquisa de filmes e séries.
- Página de detalhes de títulos.
- Lista pessoal de favoritos com armazenamento local.
- Tela-base de player com integração preparada para Expo Video.
- Integração planejada com TMDB para metadados e imagens.

## Tecnologias

- React Native
- Expo
- TypeScript
- Expo Router
- Expo Video
- AsyncStorage
- TMDB API

## Estrutura planejada

```text
CineWave/
├── app/
│   ├── (tabs)/
│   │   ├── _layout.tsx
│   │   ├── index.tsx
│   │   ├── search.tsx
│   │   └── my-list.tsx
│   ├── player/[id].tsx
│   ├── title/[id].tsx
│   └── _layout.tsx
├── src/
│   ├── api.ts
│   ├── components.tsx
│   ├── storage.ts
│   └── types.ts
├── app.json
├── eas.json
├── package.json
└── README.md
```

Esta árvore registra a organização da base V1; a implementação será adicionada e validada por etapas.

## Roadmap

### 1. Estrutura e experiência
- [x] Definir a base React Native + Expo + TypeScript.
- [x] Preparar navegação, catálogo, busca, lista pessoal, detalhes e player.
- [ ] Revisar consistência visual e acessibilidade.
- [ ] Executar typecheck, lint e testes automatizados.
- [ ] Testar em simulador e dispositivo iOS.

### 2. Catálogo
- [ ] Integrar dados de filmes e séries de ponta a ponta.
- [ ] Implementar filtros, gêneros e paginação.
- [ ] Adicionar temporadas e episódios.

### 3. Conta e sincronização
- [ ] Definir backend e banco de dados.
- [ ] Implementar autenticação segura.
- [ ] Sincronizar lista pessoal e preferências.

### 4. Reprodução
- [ ] Definir backend de mídia e provedores autorizados.
- [ ] Implementar reprodução adaptativa, controles e estados de erro.
- [ ] Adicionar legendas, faixas de áudio e seleção de qualidade conforme disponibilidade.
- [ ] Validar direitos, segurança e compatibilidade das fontes.

### 5. Qualidade e distribuição
- [ ] Testes automatizados e de integração.
- [ ] Revisão de privacidade, segurança e desempenho.
- [ ] Configurar build iOS e assinatura.
- [ ] Preparar versão de distribuição.

## Princípios
- Não incluir nem distribuir conteúdo sem autorização.
- Não armazenar chaves privadas no aplicativo.
- Não tratar uma tela de player como prova de reprodução funcional.
- Registrar como concluída apenas funcionalidade implementada e verificada.

## Estado atual

**V1 — estrutura inicial documentada.** A V1 é o ponto de partida do projeto; ainda não está pronta para produção nem possui IPA validado.
