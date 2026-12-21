---
title: "Le chiffrement est-il en danger ? Enquête sur les courbes elliptiques"
date: 2026-12-21
video_url: "https://youtu.be/x1rCN_p_Xq0"
tags: ["Cryptographie", "Courbes elliptiques", "Post-quantique", "Chrome", "IA", "Cybersécurité"]
---

# Sources — Le chiffrement est-il en danger ? Enquête sur les courbes elliptiques

Sources utilisées dans le script, classées par bloc narratif. Les sources primaires (documents officiels, standards, dépôts, papiers) passent en premier. Quand seul un relais de presse ou un blog documente un fait, c'est indiqué *(relais)*. Informations vérifiées au 16 décembre 2026 ; la situation évolue vite.

---

## Hook — le cadenas et la clé de Chrome

**Help Net Security (3 mai 2023)**
*Google Chrome: the lock icon is going away*
<https://www.helpnetsecurity.com/2023/05/03/google-chrome-https/>
À partir de Chrome 117, le cadenas est remplacé par une icône de réglages (septembre 2023). *(relais)*

**PiunikaWeb (7 décembre 2026), qui cite XDA**
*Google rushed Chrome signing key change before NSA warning*
<https://piunikaweb.com/2026/12/07/google-rushed-chrome-signing-key-change-before-nsa-warning/>
Changement de clé fusionné le 21 novembre en environ trois heures contre treize jours d'habitude ; signature P-256 + ML-DSA-44. La revue Chromium d'origine n'est pas consultable (bloquée aux robots). *(relais)*

**Google (3 décembre 2026, mis à jour le 11 décembre)**
*Keeping HTTPS connections safe in Chrome*
<https://blog.google/security/keeping-https-connections-safe-in-chrome/>
Chrome cessera de faire confiance aux clés d'autorités de certification ECDSA P-256 le 15 mars 2027. L'article ne parle pas d'IA.

---

## Acte 1 — la chaîne de confiance

**IANA — Cérémonies de signature de la clé racine DNSSEC**
<https://www.iana.org/dnssec/ceremonies>
Documents, listes de participants et vidéos des cérémonies (deux par an, diffusées en direct sur YouTube, trois cartes à puce sur sept pour activer un module).

**IANA (2020)**
*Root Key Signing Key ceremony postponed*
<https://www.iana.org/news/2020/root-key-signing-key-ceremony-postponed>
Cérémonie reportée parce qu'un coffre refusait de s'ouvrir.

**Schneier (14 février 2020)**
*DNSSEC Keysigning Ceremony Postponed Because of Locked Safe*
<https://www.schneier.com/blog/archives/2020/02/dnssec_keysigni.html>

**DigiCert**
*TLS certificate lifetimes will officially reduce to 47 days*
<https://www.digicert.com/blog/tls-certificate-lifetimes-will-officially-reduce-to-47-days>
Durée maximale des certificats : 200 jours aujourd'hui, 100 jours le 15 mars 2027, 47 jours en 2029.

**CA/Browser Forum — ballot SC-081v3**
<https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/>
Le calendrier officiel de réduction des durées de validité.

---

## Acte 2 — cacher et signer

**NIST — FIPS 197**
*Advanced Encryption Standard (AES)*
<https://csrc.nist.gov/pubs/fips/197/final>

**Diffie, W. et Hellman, M. (1976)**
*New Directions in Cryptography*
IEEE Transactions on Information Theory, DOI 10.1109/TIT.1976.1055638
L'échange de clés à la base de l'analogie des pots de peinture. Pas d'URL vérifiée : le DOI vient de la mémoire d'Alex et reste à confirmer.

**IETF — RFC 8446 (août 2018)**
*TLS 1.3*
<https://www.rfc-editor.org/rfc/rfc8446>
Les clés d'échange sont tirées au hasard à chaque connexion et jetées.

**CyberScoop (4 décembre 2026)**
*NIST post-quantum encryption standards deprecation timeline*
<https://cyberscoop.com/nist-post-quantum-encryption-standards-deprecation-timeline/>
Rob Joyce sur LinkedIn : « There is no break of RSA. Elliptic curve crypt is still solid. » *(relais)*

**YourStory**
Réponse d'Elon Musk du 29 novembre 2026 (« heard this from a few people »). Source citée sans URL dans nos notes : à compléter avant publication. *(relais)*

---

## Acte 3 — les annonces et les courbes elliptiques

**ONCD, NSA et CISA (2 décembre 2026)**
*Encryption Statement*
<https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf>
Les modèles de pointe ont résolu des problèmes de mathématiques ouverts ; pas de menace immédiate et généralisée ; appel à mettre à niveau rapidement.

**Anthropic et OpenAI (5 décembre 2026)**
*Joint statement on cryptography*
<https://www.anthropic.com/news/joint-statement-cryptography>
Faiblesses non nommées, standards post-quantiques du NIST non touchés, sans rapport avec les papiers sur les réseaux euclidiens.

**NIST — SP 800-57 Part 1 Rev. 5**
*Recommendation for Key Management*
<https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final>
Tableau des forces de sécurité : RSA 3072 bits et courbes de 256 bits offrent environ 128 bits de sécurité.

**SECG — SEC 2**
*Recommended Elliptic Curve Domain Parameters*
<https://www.secg.org/sec2-v2.pdf>
Paramètres de secp256r1 (P-256) et secp256k1 (Bitcoin).

**Scott Helme (juin 2026)**
Statistiques sur les certificats des un million de sites les plus visités : 332 437 certificats ECDSA en P-256 contre 8 061 en P-384. Source citée sans URL dans nos notes : à compléter avant publication. *(relais)*

**IETF — RFC 7748** (X25519) <https://www.rfc-editor.org/rfc/rfc7748>
**IETF — RFC 8032** (Ed25519) <https://www.rfc-editor.org/rfc/rfc8032>
**WireGuard — whitepaper** <https://www.wireguard.com/papers/wireguard.pdf>
**Signal — spécification X3DH** <https://signal.org/docs/specifications/x3dh/>
Les usages de Curve25519 dans SSH, Signal et WireGuard.

**Estimations d'ordre de grandeur (grains de sable)**
Environ 5 milliards de milliards d'atomes par grain (lancelhoff.com) et environ 7,5 milliards de milliards de grains sur Terre (NPR, université d'Hawaï). Estimations, pas de mesure : URL précises à ajouter.

---

## Acte 4 — ce que coûterait une attaque

**NSA (décembre 2026)**
*Immediate Actions to Push Toward Post-Quantum* (PP-26-4956, Ver 1.0)
<https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF>
La liste d'algorithmes « non approuvés dans CNSA 2.0 ou 1.0 » : DSA, courbes autres que P-384 et P-521, EdDSA, groupes Diffie-Hellman dépréciés. La date exacte de l'avis n'est pas établie (le PDF dit « December 2026 »).

**NSA — communiqué**
<https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>

**Schneier (3 décembre 2026)**
*NSA urging transition to post-quantum cryptography*
<https://schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html>
Cite Filippo Valsorda : « This implicates X25519/Curve25519/Ed25519 along with P-256 ». *(relais)*

**FA Magazine, d'après Bloomberg**
*Bitcoin rout deepens as AI, quantum fears shake crypto*
<https://www.fa-mag.com/news/bitcoin-rout-deepens-as-ai--quantum-fears-shake-crypto-89460.html>
Baisse de 6,8 % le 4 décembre. *(relais)*

**The Block (8 décembre 2026)**
*Bitcoin developers post-quantum upgrade proposal*
<https://theblock.co/news/ecosystems/2026-12-08-bitcoin-developers-post-quantum-upgrade-proposal-451186>
Proposition d'un type de sortie qui évite secp256k1. *(relais)*

**Pollard, J. M. (1978)**
*Monte Carlo methods for index computation (mod p)*
Mathematics of Computation, 32. L'algorithme rho. Pas d'URL dans nos notes : à compléter.

**Neil Madden (4 décembre 2026)**
*Is elliptic curve crypto broken?*
<https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/>
L'hypothèse de Menezes (attaque en racine cubique, environ 2^85 opérations). *(relais)*

**postquantum.com (5 décembre 2026)**
<https://postquantum.com/security-pqc/256-bit-elliptic-curves-broken/>
Rumeur attribuée à Menezes et Justin Drake. *(relais)*

**MIT Media Lab (4 décembre 2026)**
*Menezes speculates AI could cut P-256 work, data center needs 9,000 years*
<https://www.media.mit.edu/articles/menezes-speculates-ai-could-cut-p-256-work-data-center-needs-9-000-years/>
Estimation de Nic Carter (environ 9 000 ans pour un datacenter de GPU de 100 MW), ordre de grandeur validé par Neha Narula.

**NIST — SP 800-131A Rev. 2 (2019)**
<https://csrc.nist.gov/pubs/sp/800/131/a/r2/final>
RSA de moins de 2048 bits non permis pour la signature.

**Le précédent SHA-1**
- Schneier, *Cryptanalysis of SHA-1* (2005) : <https://www.schneier.com/blog/archives/2005/02/cryptanalysis_o.html>
- NIST (2006) : <https://csrc.nist.gov/news/2006/nist-comments-on-cryptanalytic-attacks-on-sha-1>
- SHAttered (Google et CWI, 2017) : <https://shattered.io/static/shattered.pdf>

---

## Acte 5 — l'ordinateur quantique et les clés hybrides

**Shor, P. W. (1994/1997)**
*Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer*
ArXiv — <https://arxiv.org/abs/quant-ph/9508027>

**NIST — FIPS 203 (ML-KEM)** <https://csrc.nist.gov/pubs/fips/203/final>
**NIST — FIPS 204 (ML-DSA)** <https://csrc.nist.gov/pubs/fips/204/final>
Les standards résistants au quantique. Tailles de signature : ML-DSA-44 = 2 420 octets, ECDSA P-256 = 64 octets.

**Cloudflare (29 septembre 2026, mis à jour le 4 décembre)**
*Post-quantum visibility*
<https://blog.cloudflare.com/post-quantum-visibility/>
Environ 70 % du trafic des navigateurs vers Cloudflare utilise l'hybride.

**Mozilla (3 décembre 2026)**
*Post-quantum transition*
<https://blog.mozilla.org/en/mozilla/post-quantum-transition/>
52 % des connexions TLS de Firefox ; P-384 priorisé devant X25519 quand l'hybride n'est pas disponible.

**Castryck, W. et Decru, T. (2022)**
*An efficient key recovery attack on SIDH*
ePrint 2022/975 — <https://eprint.iacr.org/2022/975>
La cassure de SIKE. Le « moins d'une heure » vient de Communications of the ACM (environ 62 minutes) ; le papier d'origine annonce environ dix minutes.

**Google (27 février 2026)**
*Cultivating a robust and efficient quantum-safe HTTPS*
<https://blog.google/security/cultivating-a-robust-and-efficient-quantum-safe-https/>
Calendrier du Chrome Root Store résistant au quantique.

**Cloudflare**
*A post-quantum CA with Merkle Tree Certificates*
<https://blog.cloudflare.com/pq-ca-with-mtcs/>
À revérifier le jour du tournage.

**RFC 10024** (hybride TLS 1.3)
Citée par le PDF de la NSA, non relue, aucune URL vérifiée dans nos notes.

---

## Crise — les papiers et le secret

**Anthropic — dépôt formal-math**
GitHub — <https://github.com/anthropics/formal-math>
Les quatre papiers sur les réseaux euclidiens, dont *Galactic quasi-polynomial quantum algorithms for integral and module lattices*, vérifiés en Lean 4.

**Anthropic**
*Riemann zeta*
<https://www.anthropic.com/news/riemann-zeta>
La méthode multi-agents documentée par Anthropic pour un autre résultat. Son application aux papiers sur les réseaux euclidiens n'est pas documentée.

**Cryptography Incident Review Group (30 novembre 2026)**
Évaluation : plus de 2^1000 opérations quantiques contre ML-KEM-512 et ML-DSA-44.
- <https://betanews.com/article/anthropic-claude-lattice-cryptography-papers/> *(relais)*
- <https://letsdatascience.com/blog/claude-found-crack-post-quantum-encryption-galactic> *(relais)*

**Kerckhoffs, A. (1883)**
*La cryptographie militaire*
Journal des sciences militaires — <https://www.petitcolas.net/kerckhoffs/>

**Cloudflare (2014)**
*How the NSA may have put a backdoor in RSA's cryptography*
<https://blog.cloudflare.com/how-the-nsa-may-have-put-a-backdoor-in-rsas-cryptography-a-technical-primer/>
Contexte de Dual EC DRBG.

**CSO Online**
*NSA urges immediate post-quantum shift after AI labs report cryptography breakthroughs*
<https://www.csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html> *(relais)*

**BleepingComputer (8 décembre 2026)**
*Anthropic blocks AI-assisted cryptanalysis amid fears of ECC weakness*
<https://www.bleepingcomputer.com/news/security/anthropic-blocks-ai-assisted-cryptanalysis-amid-fears-of-ecc-weakness/>
Mise à jour de la politique d'usage d'Anthropic. *(relais)*

---

## Leçon — que faire

**OpenSSH — notes de version**
<https://www.openssh.com/releasenotes.html>
Ed25519 par défaut depuis la 9.5, avertissement sur l'échange de clés non post-quantique depuis la 10.1.

**Linuxiac**
*OpenSSH 10.6 released with security hardening, post-quantum support*
<https://linuxiac.com/openssh-10-6-released-with-security-hardening-post-quantum-support/>
Signature hybride `ssh-keygen -t mldsa44-ed25519`. *(relais)*

**Let's Encrypt (24 novembre 2025)**
*Gen Y hierarchy*
<https://letsencrypt.org/2025/11/24/gen-y-hierarchy.html>
Seule la racine ISRG Root YE est confirmée en ECDSA P-384 ; la page ne précise pas les intermédiaires.

**OWASP Top 10 (2025)**
<https://owasp.org/Top10/2025/>
Contrôle d'accès défaillant, mauvaise configuration, défaillances cryptographiques, injection.

---

*Sources compilées le 21 décembre 2026.*
