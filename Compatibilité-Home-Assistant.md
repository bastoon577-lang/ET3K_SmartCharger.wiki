<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/9b374b63-7f9b-422f-924e-f8ca3a1aae5c"/>
  </picture>
</div>

**Le SmartCharger peut être rendu compatible pour fonctionner avec l'environnement [Home Assistant](https://www.home-assistant.io/)**, un logiciel gratuit et open-source qui centralise et automatise tous les appareils connectés de la maison sur une seule interface.

> ⚠️ Je pars du principe qu'une installation **Home Assistant est déjà déployée sur votre installation** et que **vous n'êtes pas en mesure de [flasher l'ESP01](https://github.com/bastoon577-lang/ET3K_SmartCharger/wiki/Compilation-du-ET3K_SmartCharger#flasher-lesp01)** pour effectuer la migration vers la compatibilité Home Assistant.
Je vous donne donc ici les moyens d'effectuer la migration sans avoir à flasher l'ESP01.

*******
Table des matières
 1. [Installer le SmartCharger sur votre réseau](https://github.com/bastoon577-lang/ET3K_SmartCharger/wiki/Compatibilit%C3%A9-Home-Assistant#installer-le-smartcharger-sur-votre-r%C3%A9seau) 
 2. [Installation de ESPHome](https://github.com/bastoon577-lang/ET3K_SmartCharger/wiki/Compatibilit%C3%A9-Home-Assistant/#installation-de-esphome)
 3. [Génération du firmware](https://github.com/bastoon577-lang/ET3K_SmartCharger/wiki/Compatibilit%C3%A9-Home-Assistant#g%C3%A9n%C3%A9ration-du-firmware)
 4. [Migration vers le firmware Home Assistant par OTA](https://github.com/bastoon577-lang/ET3K_SmartCharger/wiki/Compatibilit%C3%A9-Home-Assistant/#migration-vers-le-firmware-home-assistant-par-ota)
 5. [Re-migration vers un SmartCharger_vx-xx-xx par OTA](https://github.com/bastoon577-lang/ET3K_SmartCharger/wiki/Compatibilit%C3%A9-Home-Assistant/#re-migration-vers-un-smartcharger_vx-xx-xx-par-ota)
*******

## Installer le SmartCharger sur votre réseau

Effectuez le déploiement du SmartCharger sur votre réseau.

## Installation de ESPHome

Dans l'interface de Home Assistant, installez l'application **ESPHome**:
<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/ab4bef05-8cfb-4c42-b610-eaa2d195fa32"/>
  </picture>
</div>

## Génération du firmware

Générer le **firmware compatible avec Home Assistant** en utilisant l'application **ESPHome** (installée précédemment) en prenant soins :
* D'injecter le fichier YAML ci-dessous,
* De modifier vos SSID/Clé Wifi,
* De cliquer sur "Télécharger le binaire du firmware",
* De télécharger le firmware.

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/3421fe4a-048d-44af-b646-c666425dc243"/>
  </picture>
</div>

**Fichier .YAML:**
```
En travaux !!!
```

Ce fichier YAML reflète le fonctionnel actuel du SmartCharger et permet:
* De positionner la charge du VE en Heures Creuse Uniquement,
* De paramétrer le courant de charge,
* De paramétrer le courant dégradé,
* De voir le statut de charge de la borne,
* De voir le courant de charge du VE,
* D'effectuer un Reset sur l'appuis du bouton Reset.

## Migration vers le firmware Home Assistant par OTA

La mise à jour du SmartCharger peut être effectuer avec [l'utilitaire OTA_Updater.exe](https://github.com/bastoon577-lang/OTA_Updater).
<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/bffdc1ac-714e-4903-89a8-02d2d4185db6"/>
  </picture>
</div>

Le données issues du Module TIC seront alors disponibles dans l'interface de Home Assistant :

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/e83504f6-8d16-4796-8863-a0f3246de886"/>
  </picture>
</div>

## Re-migration vers un SmartCharger_vx-xx-xx par OTA

Le retour vers le firmware d'origine SmartCharger_vX-XX-XX est possible en utilisant l'interface Web du SmartCharger Home assistant.
Pour se faire :
* Rendez-vous dans les [Releases SmartCharger](https://github.com/bastoon577-lang/Module_TIC/releases)
* Téléchargez le binaire SmartCharger_vX-XX-XX.bin
* Mettre à jour le SmartCharger au travers de son interface Web.

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/0f875ec3-18a0-47de-946e-e775776f7b88"/>
  </picture>
</div>


#### Auteur : *Sébastien DALIGAULT*. 