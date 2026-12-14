# Classroom Mobile

Aplicativo mobile de gerenciamento de turmas, feito com **Ionic React** e **Capacitor**. Lista as
turmas de uma API REST, permite criar e excluir turmas e guarda no dispositivo o endereço da API
configurado pelo usuário.

Projeto da universidade (UNIJUÍ, 2024). É a versão mobile do
[classroom-web](https://github.com/Chris-Mathias/classroom-web) e usa a mesma
[API](https://github.com/ChristianGCa/classroom-backend).

## Funcionalidades

- Lista de turmas em cartões.
- Criação de turma por modal e exclusão de turmas.
- Endereço da API configurável no próprio app, salvo com Capacitor Preferences.
- Interface com os componentes do Ionic, pronta para Android e iOS via Capacitor.

## Tecnologias

Ionic React, Capacitor, TypeScript e Vite.

## Como executar

Requer Node.js 18 ou mais recente e a [API](https://github.com/ChristianGCa/classroom-backend)
rodando.

```bash
npm install
npm run dev
```

No app, abra o menu e informe o endereço da API.

Para gerar o app Android, com o Android Studio instalado:

```bash
npm run build
npx cap add android
npx cap open android
```
