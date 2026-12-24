<p align="center"><img src="assets/Meau_marca_2.png" alt="Meau" width="320"/></p>

Aplicativo de adoção de animais, feito em React Native (Expo) com Firebase. Permite cadastrar animais, buscar pets para adoção, demonstrar interesse e concluir a adoção.

<p align="center"><img src="media/tela_inicial.png" alt="Tela inicial do Meau" width="260"/></p>

## Como rodar

Requer [Node.js](https://nodejs.org/) 18 ou mais novo (testado no 18 e no 24).

```bash
git clone https://github.com/ciriatico/MEAW.git
cd MEAW
npm install
npm run web
```

Abra `http://localhost:19006` no navegador, se ele não abrir sozinho.

O projeto usa o Expo SDK 48, que o Expo Go atual não suporta mais; para rodar no celular, use um emulador com a versão do Expo Go para o SDK 48 ou atualize o SDK.

O login e os dados dependem do projeto Firebase original. Para usar o seu, troque as configurações em `firebase.js`.

---

> **Sobre esta versão:** o projeto original foi feito sem IA. Em 24/12/2026, o repositório foi revitalizado com auxílio de IA (Claude). [Ver a versão original](https://github.com/ciriatico/MEAW/tree/v1.0.0).
>
> O que a IA fez:
> - Fixou versões compatíveis com o Expo SDK 48 e trocou a biblioteca de checkbox, corrigindo erros de build na web.
> - Reescreveu este README. O login e os dados no Firebase não foram testados.
