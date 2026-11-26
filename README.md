# 🛍️ Black Friday : le skill Claude qui démasque les fausses promos

**Le prix barré, des fois, il est gonflé. Juste pour te faire croire à une promo.**

Depuis le 28 mai 2022, en France, le prix barré d'une réduction doit être le prix le plus bas pratiqué dans les 30 jours d'avant (article L112-1-1 du Code de la consommation). Ce skill gratuit pour Claude va chercher l'historique, fait le calcul et te dit si la promo est vraie.

Il sait faire cinq choses :

- 🏷️ **Le vrai prix** : il compare le prix barré au prix le plus bas des 30 derniers jours et te donne la vraie réduction.
- 🔍 **Boutique fiable ?** : le site vu dans une pub Instagram, il regarde depuis quand il existe, qui vend et comment tu paies.
- 🧾 **L'abonnement caché** : l'« essai gratuit » ou le « 1 € le premier mois », il lit les conditions et te dit ce que tu vas vraiment payer.
- 🎯 **La chasse aux deals** : tu lui donnes ta liste d'envies, il cherche le meilleur prix pour chaque produit, livraison comprise.
- ⚖️ **Tes droits** : retard, retour, refus de remboursement, il te dit ce que tu peux faire et t'écrit le message pour le vendeur.

À chaque fois : un verdict (✅ bon plan, 🟡 promo moyenne, 🔴 fausse promo ou risque), les chiffres, les liens de ses sources, et ce qu'il ferait à ta place. Il ne te pousse jamais à acheter : parfois, le meilleur deal, c'est de ne rien acheter.

---

## Ce qu'il te faut

- **Claude** (app Claude web ou bureau, ou Claude Code). Ça marche aussi avec un compte gratuit.
- **La recherche web activée** dans Claude, pour qu'il aille chercher les prix.

## L'installer

### App Claude (web ou bureau)

1. Télécharge [`black-friday.zip`](black-friday.zip) (ne le décompresse pas).
2. Dans Claude : **Settings → Capabilities**, vérifie que l'exécution de code et la création de fichiers est activée.
3. Puis **Customize → Skills → + → Create skill → Upload a skill**, et choisis `black-friday.zip`.
4. Vérifie qu'il est activé, ouvre une nouvelle conversation et parle-lui normalement.

### Le plus simple dans Claude Code : demande à Claude

Colle ce lien dans Claude Code et écris : « Installe ce skill pour moi »
```
https://github.com/tech-ia-oui/black-friday-skill
```

### Claude Code, en plugin

Dans ton terminal :
```bash
claude plugin marketplace add tech-ia-oui/black-friday-skill
claude plugin install black-friday@tech-ia-oui
```
Puis ouvre une nouvelle session Claude Code.

### Claude Code, à la main

```bash
git clone https://github.com/tech-ia-oui/black-friday-skill
mkdir -p ~/.claude/skills && cp -r black-friday-skill/skills/black-friday ~/.claude/skills/
```

## L'utiliser

Parle-lui normalement, par exemple :
```
Cette promo, elle est vraie ? [lien du produit]
```
```
J'ai vu ce site dans une pub, il est fiable ? [lien]
```
```
C'est quoi le piège dans cet essai gratuit ? [lien ou conditions]
```
```
Voilà ma liste d'envies pour le Black Friday : casque audio, console, aspirateur. Trouve-moi le meilleur prix pour chacun, livraison comprise.
```
```
J'ai commandé le 20, toujours rien reçu. Je fais quoi ? Écris-moi le message pour le vendeur.
```

## ⚠️ Honnêtement

- Il fait chercher Claude sur le web : il peut tomber sur un **prix pas à jour**. Vérifie toujours le prix au moment de payer.
- Certains sites **bloquent la recherche** de Claude : dans ce cas, il te demande une capture de la page ou de l'historique.
- Il ne fabrique jamais un prix, une date ou un avis : s'il n'a pas pu vérifier, il te le dit.
- Ce n'est pas un conseil juridique. Pour un vrai litige : [SignalConso](https://signal.conso.gouv.fr).

---

Fait par **Tiao** · [@tech.ia.oui](https://www.instagram.com/tech.ia.oui/) sur Instagram · Le guide pas à pas : [bounkhong.de/deal](https://bounkhong.de/deal)

*Moi c'est Tiao : même si tu codes pas, l'IA va bosser pour toi. Tech, IA, oui.*

Licence MIT.
