# Protótipo mobile de TCC

Projeto acadêmico que implementa login local com SQLite, persistência da sessão e navegação entre telas protegidas.

## Funcionalidades

- Consulta dos usuários de demonstração em um banco SQLite no dispositivo.
- Restauração da sessão com AsyncStorage ao reabrir o aplicativo.
- Navegação após o login e opção de sair da sessão. As telas de lista e pagamento são esboços de interface.

## Tecnologias

JavaScript, React Native, Expo SDK 51, Expo Router, Expo SQLite e AsyncStorage.

## Como executar

Com Node.js e npm instalados, execute:

```bash
git clone https://github.com/murillobenicio/App_Tcc.git
cd App_Tcc
npm ci
npm start
```

Abra o projeto em um ambiente Android ou iOS compatível com Expo SDK 51. O aplicativo inicializa o banco local com contas de demonstração.
