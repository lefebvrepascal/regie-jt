# Historique des versions

## 1.8.0 — décembre 2026
- **Traduction des sous-titres en français** : la régie détecte la langue des sous-titres et, si c'est de l'anglais (ou une autre langue étrangère), les traduit en français avec le traducteur intégré à Google Chrome (sur l'ordinateur, sans compte). Mention « TRADUIT · EN → FR » au-dessus. Bouton « Préparer la traduction » pour télécharger le traducteur une fois.

## 1.7.0 — décembre 2026
- **Sous-titres en direct** : bouton *Sous-titres* (touche U) et réglages dans l'onglet Caméra (8 langues). L'iPad à l'antenne (caméra ou présentatrice) transcrit avec la dictée de Safari ; la régie incruste les sous-titres dans l'image programme (enregistrement, direct, OBS, écrans). Première fois : bouton « Activer les sous-titres » sur l'iPad. Sécurité : si iOS coupe le micro en lançant la dictée, la dictée s'arrête et le son est rétabli.

## 1.6.0 — décembre 2026
- **Bouton ÉCRANS** : diffuse le JT en direct (image habillée et son) sur les écrans de l'application **Affichage**, à la place de leurs playlists. Choix des écrans (tous ou certains) et réglages dans l'onglet Caméra › *Diffusion sur les écrans* (adresse de l'Affichage + clé de la régie). Les écrans reprennent leur playlist à l'arrêt, ou seuls au bout de quelques minutes si la régie est fermée.

## 1.5.0 — décembre 2026
- **« Reportage terminé »** : quand un iPad caméra est à l'antenne, le journaliste a un grand bouton pour prévenir la régie que son reportage est fini (on peut annuler en le retouchant). La régie affiche une alerte bleue au-dessus de l'image programme, avec un double bip et la vignette qui clignote, et un bouton (ou la touche Entrée) pour rendre l'antenne au présentateur.

## 1.4.0 — novembre 2026
- **Sortie vers OBS Studio** : onglet Caméra › *Sortie vers OBS Studio*, adresse à coller dans une source **Navigateur** d'OBS (1280 × 720, « Contrôler l'audio via OBS »). OBS reçoit l'image programme habillée et le son du JT, sans l'interface, et se reconnecte tout seul si la régie est rechargée.
- La régie libère son code en quittant la page et réessaie seule si le code semble encore pris : plus de « code déjà utilisé » après un simple rechargement.

## 1.3.0 — novembre 2026
- **Débit réseau fortement réduit** : seul l'iPad à l'antenne (ou prévenu) envoie une image de qualité. Les autres envoient une petite image (240p, 12 images/s, ≈ 0,15 Mb/s) suffisante pour les vignettes. Avec plusieurs élèves connectés, le flux total est divisé par 4 à 8.
- Réglage **Débit des iPad** dans l'onglet Caméra : Économe (Wi-Fi chargé), Normal (conseillé), Haute qualité. Appliqué en direct à tous les iPad connectés.
- Affichage du **flux reçu** en temps réel par la régie.

## 1.2.2 — novembre 2026
- **Code d'accès des iPad modifiable** : dans la régie (onglet Caméra), bouton **Changer le code** pour choisir un nouveau code de 5 lettres ou chiffres, ou en tirer un au hasard. Le code est mémorisé sur l'appareil de régie ; les QR codes sont régénérés et les iPad déjà connectés doivent se reconnecter avec le nouveau code.

## 1.2.1 — novembre 2026
- **Prompteur de l'iPad présentateur** : la taille du texte s'adapte à l'écran de l'iPad (la taille réglée en régie vaut pour un grand écran). Boutons **A− / A+** sur l'iPad pour l'ajuster, réglage mémorisé sur l'appareil.
- **Micros des iPad** : le micro d'un iPad (présentateur ou caméra) n'est ouvert que lorsque cet iPad est à l'antenne ; tous les autres sont coupés. Le mode « Son ouvert » est réservé au micro de la régie.

## 1.2.0 — novembre 2026
- **Réseaux scolaires filtrés** (ex. wifipedago) : la mise en relation des iPad passe par les fonctions Netlify du site (`/api/signal`), en HTTPS ordinaire, au lieu du WebSocket du serveur public PeerJS souvent bloqué. Retour automatique à PeerJS si les fonctions sont absentes.
- **Relais d'image TURN** facultatif (`/api/ice`, Cloudflare gratuit jusqu'à 1 000 Go/mois) : l'image passe par internet sur le port 443 quand le Wi-Fi isole les appareils.
- Bouton **Tester le réseau** (régie et iPad) : diagnostic en clair et conduite à tenir.
- Message clair quand une même régie est ouverte deux fois.

## 1.1.0 — novembre 2026
- Choix du rôle de chaque appareil : **régie** (ne filme pas), **présentateur** (fond vert + prompteur) ou **caméra**.
- Le prompteur s'affiche sur l'iPad présentateur et suit la régie (lecture, vitesse, taille, changement de sujet).
- Deux QR codes dans la régie : présentateur et caméras.
- Réglages par défaut selon le rôle : présentateur incrusté avec micro ouvert, caméras en plein cadre avec son automatique.
- La caméra de la régie devient facultative.

## 1.0.0 — novembre 2026
Première version publique.
- Incrustation fond vert en temps réel, 6 décors, décor personnalisé (image ou vidéo).
- Habillage : logo, « EN DIRECT », horloge, bandeau défilant, bandeau titre, générique avec jingle.
- Conducteur avec illustrations (image ou vidéo MP4) affichées à la mise à l'antenne.
- Prompteur plein écran ou en fenêtre séparée.
- iPad caméras en réseau (WebRTC) avec voyant d'antenne, bouton « Prévenir » et décompte.
- Mixage du son par caméra (auto / ouvert / coupé), vumètres, écoute au casque.
- Enregistrement de l'émission et direct RTMP via le relais local (Facebook, Instagram, LinkedIn, YouTube).
