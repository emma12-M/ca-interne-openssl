# Autorité de certification interne avec OpenSSL

Projet personnel d'apprentissage de la PKI, réalisé en décembre 2026 dans une machine virtuelle Debian (VirtualBox), avec OpenSSL 3.5.7.

**Objectif :** comprendre de bout en bout le cycle de vie d'un certificat : créer une autorité de certification (CA) racine, émettre un certificat pour un serveur, l'utiliser en HTTPS, puis le révoquer.

> Il s'agit d'un laboratoire pédagogique, pas d'une PKI de production. Les limites sont listées en bas de page.

## Ce que j'ai réalisé

| Étape | Ce qui a été fait | Preuve |
| --- | --- | --- |
| 1 | CA racine : clé RSA 4096 bits protégée par phrase de passe, certificat auto-signé valable 10 ans | [identité](captures/01-ca-racine-identite.png), [extensions](captures/02-ca-racine-extensions.png) |
| 2 | Serveur `serveur.local` : clé RSA 2048 bits et demande de certificat (CSR) avec un SAN | [CSR](captures/03-csr-serveur.png) |
| 3 | Signature du CSR par la CA, certificat valable 90 jours | [signature](captures/04-signature-par-la-ca.png), [verify OK](captures/05-verify-ok-index-valide.png), [identité](captures/06-certificat-serveur-identite.png), [extensions](captures/07-certificat-serveur-extensions.png) |
| 4 | HTTPS avec `openssl s_server` et tests avec `curl` | [sans CA : échec](captures/08-curl-sans-cacert-echec.png), [avec CA : succès](captures/09-curl-avec-cacert-succes.png) |
| 5 | Révocation du certificat et publication d'une CRL | [révocation et CRL](captures/10-revocation-et-crl.png), [index](captures/11-index-revoque.png), [rejet](captures/12-verification-certificat-revoque.png) |

Environnement : [version d'OpenSSL](captures/00-version-openssl.png). La configuration utilisée est dans [`openssl.cnf`](openssl.cnf).

## Commandes principales

```bash
# Arborescence de la CA
mkdir -p ~/pki/root-ca/{certs,crl,newcerts,private} ~/pki/server
cd ~/pki/root-ca && chmod 700 private
touch index.txt && echo 1000 > serial && echo 1000 > crlnumber

# 1. CA racine
openssl genrsa -aes256 -out private/ca.key 4096
openssl req -config openssl.cnf -key private/ca.key -new -x509 -days 3650 \
  -sha256 -extensions v3_ca -out certs/ca.crt -subj "/C=FR/O=Lab 3IL/CN=Lab 3IL Root CA"

# 2. Clé et demande de certificat du serveur
cd ~/pki/server
openssl genrsa -out serveur.key 2048
openssl req -new -key serveur.key -out serveur.csr \
  -subj "/C=FR/O=Lab 3IL/CN=serveur.local" -addext "subjectAltName=DNS:serveur.local"

# 3. Signature par la CA, puis vérification
cd ~/pki/root-ca
openssl ca -config openssl.cnf -extensions server_cert -days 90 -notext \
  -md sha256 -in ../server/serveur.csr -out ../server/serveur.crt
openssl verify -CAfile certs/ca.crt ../server/serveur.crt

# 4. Serveur HTTPS de test et clients
cd ~/pki/server
openssl s_server -accept 8443 -cert serveur.crt -key serveur.key -www
curl https://serveur.local:8443/                                    # échec : CA inconnue
curl --cacert ~/pki/root-ca/certs/ca.crt https://serveur.local:8443/ # succès

# 5. Révocation et CRL
cd ~/pki/root-ca
openssl ca -config openssl.cnf -revoke ../server/serveur.crt
openssl ca -config openssl.cnf -gencrl -out crl/ca.crl
openssl verify -CAfile certs/ca.crt -CRLfile crl/ca.crl -crl_check ../server/serveur.crt
```

## Ce que j'ai compris

- **Chaîne de confiance :** le certificat du serveur est signé par la clé privée de la CA. Un client le vérifie avec la clé publique de la CA, présente dans `ca.crt`. Sans `--cacert`, `curl` ne connaît pas ma CA et refuse la connexion (`unable to get local issuer certificate`). Avec `--cacert`, je lui indique ma CA comme racine de confiance et la vérification réussit.
- **Ce qui prouve l'émetteur :** la signature numérique, que seule la clé privée de la CA peut produire. L'`Issuer` et l'`Authority Key Identifier` indiquent quelle CA est censée avoir signé, mais ce ne sont que des champs.
- **CSR :** il contient la clé publique et l'identité demandée, jamais la clé privée, qui reste sur le serveur.
- **SAN :** le champ `subjectAltName` est exigé par les navigateurs modernes pour identifier le nom du serveur.
- **`CA:TRUE` et `CA:FALSE` :** seule la racine peut signer d'autres certificats.
- **Durées de validité :** la racine est la base de la confiance et reste très protégée, donc elle dure longtemps (10 ans). Le certificat du serveur est plus exposé, donc il est court (90 jours), pour limiter les dégâts en cas de vol de sa clé.
- **Révocation :** un certificat révoqué est rejeté même s'il n'a pas expiré et que sa signature est valide. La CA l'a déclaré non fiable, et le vérificateur consulte la CRL. La CRL est une liste que le client doit télécharger. OCSP est l'alternative, où le client interroge en ligne l'état d'un certificat précis.

## Limites et pistes d'amélioration

- Une seule CA racine, en ligne, sans CA intermédiaire. Dans un vrai déploiement, la racine reste hors ligne et ce sont des CA intermédiaires qui émettent les certificats.
- Révocation par CRL uniquement, sans point de distribution (CDP) ni OCSP.
- Clés protégées par phrase de passe (CA) ou en clair (serveur), sans module matériel (HSM).
- Pas d'automatisation du renouvellement des certificats.
- Idées pour la suite : ajouter une CA intermédiaire, tester OCSP, automatiser l'émission avec un script, explorer les algorithmes post-quantiques proposés par OpenSSL 3.5 (ML-KEM, ML-DSA).

## Sécurité

Les clés privées (`*.key`) ne sont jamais publiées : elles sont exclues par le fichier `.gitignore`.
