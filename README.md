# Discord Message Sender

Un script Node.js simple pour envoyer des messages automatiques dans un salon Discord.

## ⚙️ Configuration

Modifie le fichier `config.json` avant de lancer le script :

```json
{
    "token": "TOKEN_SELFBOT",
    "channel_name": "Nom_Des_Salons",
    "message": "Textes_A_Envoyer"
}
```

| Champ | Description |
|---|---|
| `token` | Le token de ton bot Discord |
| `channel_name` | Le nom exact du salon où envoyer le message |
| `message` | Le message à envoyer |

## 🚀 Lancement

```bash
node index.js
```

## 📦 Prérequis

- [Node.js](https://nodejs.org/) installé sur ta machine
- Les dépendances installées via :

```bash
npm install
```

## ⚠️ Avertissement

> **Je ne suis pas responsable de l'utilisation qui est faite de ce code.**
> Toute utilisation de ce script est à tes risques et périls. Assure-toi de respecter les [Conditions d'utilisation de Discord](https://discord.com/terms) ainsi que les lois en vigueur dans ton pays. L'auteur décline toute responsabilité en cas d'abus, de bannissement de compte, ou de toute autre conséquence liée à l'usage de cet outil.
