# 🚗 Smart Car Assurance - Présentation Simple

**En une phrase** : Un système connecté dans une voiture qui envoie les données de conduite à l'assurance pour adapter les tarifs d'assurance.

---

## Le problème

Aujourd'hui, une assurance automobile :
- Fixe les tarifs sans connaître comment tu conduis
- Facture pareil pour un bon conducteur et un mauvais
- Ne peut pas intervenir avant un accident

**Résultat** : Les tarifs sont impersonnels et injustes.

---

## La solution : Smart Car

On installe une "boîte noire" dans la voiture qui :
1. **Collecte** les données de conduite (vitesse, localisation, freinages, accélérations)
2. **Envoie** ces données à l'assurance en temps réel via internet
3. **Permet** à l'assurance de voir le profil réel du conducteur
4. **Adapte** les tarifs d'assurance en fonction du comportement

---

## Pour qui ?

### Les automobilistes
- Priment d'assurance personnalisées
- Réduction si bon conducteur
- Preuve de conduite responsable

### Les assurances
- Meilleure analyse des risques
- Réduction des sinistres
- Données réelles vs hypothèses

### Smart Car (l'entreprise)
- Vend ce service aux assurances
- Reçoit des données de milliers de véhicules
- Fait de l'analytique + alertes

---

## Le matériel embarqué
- Raspberry Pi
- ESP32-H2 #1 (Thread) → température
- ESP32-H2 #2 (Thread) → GPS + accéléromètre
- ESP32-LoRa (Heltec) → distance
- GrovePi (capteurs Grove)
- Écran LCD
- Caméra PiCam
- LED, Buzzer, Relais
- Lecteur RFID/NFC

## Comment ça marche techniquement

- **Niveau 1** : Capteurs + Raspberry Pi (collecte)
- **Niveau 2** : Serveur assurance (stockage + API)
- **Niveau 3** : Plateforme Smart Car (dashboards + contrôle)
- **Niveau 4** : Services cloud (SMS, support, analytics)
