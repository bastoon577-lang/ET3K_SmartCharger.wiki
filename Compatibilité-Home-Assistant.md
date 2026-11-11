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
* D'injecter l'un des [fichiers YAML](https://github.com/bastoon577-lang/ET3K_SmartCharger/tree/main/HOME_ASSISTANT#configurations) en fonction du mode utilisé et de votre réseau électrique,
* De modifier vos SSID/Clé Wifi,
* De cliquer sur "Télécharger le binaire du firmware",
* De télécharger le firmware.

> ⚠️ Modifier vos SSID et clé WIFI avec les informations liées à votre point d'accès (BOX, routeur, etc.) :
> ```
> wifi:
>   ssid: !secret wifi_ssid
>   password: !secret wifi_password
> ```

> ⚠️ Prendre la clé API fournie à la création de l'équipement:
> ```
> api:
>      encryption:
>        key: "v5osKlnEuPECpmbMberIlnRmkW9O+vbxpt0vTiOsX8k="
> ```

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/a847eb3a-9e17-40f2-a06b-86e285819ed4"/>
  </picture>
</div>

Ce fichier YAML reflète le fonctionnel actuel du SmartCharger et permet:
* De positionner la charge du VE en Heures Creuse Uniquement,
* De paramétrer le courant de charge,
* De paramétrer le courant dégradé,
* De voir le statut de charge de la borne,
* De voir le courant de charge du VE,
* D'effectuer un Reset sur l'appuis du bouton Reset.

## Migration vers le firmware Home Assistant par OTA

La mise à jour du SmartCharger peut être effectuer avec [l'utilitaire OTA_Updater.exe](https://github.com/bastoon577-lang/OTA_Updater).

> ⚠️ La mise à jour doit être effectuée en 2 étapes:
> 1. Mise à jour du SmartCharger avec le firmware [Shim](https://github.com/bastoon577-lang/Shim#shim).
> 2. Mise à jour du SmartCharger avec le **firmware compatible avec Home Assistant** (généré précédemment).
> Vous trouverez plus de détails dans le chapitre **Mettre à jour le SmartCharger** du [USER MANUAL](https://github.com/bastoon577-lang/ET3K_SmartCharger/blob/main/USER_MANUAL/Notice%20SmartCharger.pdf).

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/f925f9e8-f273-4497-ab10-6fd154f57456"/>
  </picture>
</div>

Le données issues du SmartCharger seront alors disponibles dans l'interface de Home Assistant :

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/454664a1-c343-4a3c-aa14-d02b2984fbfa"/>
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