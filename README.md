# Blueprints Home Assistant

## ⚡ Pilote intelligent de recharge VE

Recharge en Heures Creuses, arrêt à la cible %, mode forcé et garde-fous physiques. Fonctionne avec n'importe quel véhicule et n'importe quelle borne, câble nomade ou prise connectée.

[![Importer le blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fnickdesi%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Frecharge_intelligente_ve.yaml)

URL à coller dans **Paramètres › Automatisations › Blueprints › Importer** :

```
https://github.com/nickdesi/home-assistant-blueprints/blob/main/blueprints/automation/recharge_intelligente_ve.yaml
```

### Ce que ça règle

| Problème | Comportement du blueprint |
|---|---|
| Bips ou réveil du chargeur la nuit quand la voiture n'est pas branchée | Aucun ordre n'est envoyé (courant, start) sans branchement avéré |
| Le chargeur repart seul en Heures Pleines (rebranchement 230 V, micro-coupure) | Détection par la **puissance réelle**, même si l'état reste figé, puis arrêt |
| Ordre Stop/Start ignoré par le chargeur (cloud, Tuya…) | Boucle vérifiée, 3 essais max, plus un watchdog toutes les 15 min |
| Charge sur borne publique interprétée comme une charge à domicile | La télématique véhicule n'est prise en compte qu'avec la présence au domicile |
| Télématique en retard de 1-2 min après le branchement | Les états `paused` et `charging` ainsi que la puissance comptent comme « branché » |
| Charge jusqu'à 100 % alors qu'on veut 80 % | Arrêt à la cible, sans relance si on est à moins de X % (hystérésis) |
| Bips à chaque mise à jour de la consigne d'ampérage | La consigne n'est écrite qu'avant un démarrage, et seulement si elle est inférieure au nominal |
| Surchauffe de la prise ou du boîtier | Coupure immédiate, pas de redémarrage avant -10 °C |

### Entrées

Seules **4 entrées sont obligatoires** : SoC, puissance du chargeur, entité start, entité stop. Tout le reste est optionnel.

| Entrée | Obligatoire | Exemple |
|---|---|---|
| Niveau de batterie | ✅ | `sensor.ma_voiture_batterie` |
| Puissance active du chargeur (W) | ✅ | `sensor.borne_puissance` |
| Entité de démarrage (button ou switch) | ✅ | `button.borne_start` / `switch.borne_charge` |
| Entité d'arrêt (button ou switch) | ✅ | `button.borne_stop` / le même switch |
| État du chargeur | — | `sensor.borne_etat` (`charging`, `plugged_in`…) |
| Câble branché (télématique) | — | `binary_sensor.ma_voiture_prise` |
| Véhicule au domicile | — | `device_tracker.ma_voiture` ou `binary_sensor` |
| Cible de charge | — | `input_number.limite_de_charge_cible` |
| Consigne d'ampérage | — | `number.borne_courant` |
| Capteur de tarif | — | `sensor.linky_current_price` |
| Sélecteur de mode | — | `input_select.mode_de_charge_ve` |
| Température boîtier ou prise | — | `sensor.borne_temperature` |

Les valeurs textuelles (états « en charge », états « branché », valeur « Heures Creuses », libellés des modes) sont modifiables pour s'adapter à n'importe quelle intégration.

### Exemples de correspondance

| Matériel | Start / Stop | État « en charge » | Tarif HC |
|---|---|---|---|
| Câble nomade Tuya (tuya-local) | `button.*_charge` / `button.*_stop` | `charging` | Linky : `HEURE CREUSE` |
| Prise connectée (Shelly, Green'Up, Zigbee) | même `switch.*` pour start et stop | puissance > 100 W | EDF Tempo, etc. |
| Wallbox / Easee / Zaptec | `switch.*` ou `button.*` de l'intégration | `charging` / `Charging` | `binary_sensor` HC : `on` |

### Helpers recommandés

**Paramètres › Appareils et services › Entrées** :

1. `input_number.limite_de_charge_cible` : min 50, max 100, pas 5, unité `%`
2. `input_select.mode_de_charge_ve` : options `Heures Creuses (Auto)` et `Charge Forcée (Max)`

### Carte cockpit (optionnelle)

Dépendances (Marketplace / HACS) : `button-card`, `mushroom`, `vertical-stack-in-card`.
Remplacez les 5 entités en tête du code par les vôtres.

```yaml
type: custom:vertical-stack-in-card
variables: {}
cards:
  - type: custom:button-card
    show_name: false
    show_icon: false
    show_state: false
    variables:
      soc: sensor.ma_voiture_batterie
      range: sensor.ma_voiture_autonomie
      target: input_number.limite_de_charge_cible
      power: sensor.borne_puissance
      plug: binary_sensor.ma_voiture_prise
    styles:
      card:
        - background: linear-gradient(180deg, rgba(24,32,54,.75), rgba(15,23,42,.85))
        - border-radius: 20px
        - padding: 12px 18px
    custom_fields:
      content: |
        [[[
          const st = (e) => states[e] ? states[e].state : null;
          const soc = parseFloat(st(variables.soc)) || 0;
          const range = st(variables.range) ?? '--';
          const target = parseFloat(st(variables.target)) || 80;
          const p = parseFloat(st(variables.power)) || 0;
          const charging = p > 100;
          const label = charging ? `⚡ En charge (${(p/1000).toFixed(1)} kW)`
            : st(variables.plug) === 'on' ? '🔌 Branché' : '🅿️ Débranché';
          return `
            <div style="color:#fff;font-size:.85rem;opacity:.8;margin-bottom:6px">${label}</div>
            <div style="display:flex;align-items:center;gap:14px">
              <b style="font-size:1.2rem">${Math.round(soc)}%</b>
              <div style="flex:1;position:relative;height:10px;background:rgba(255,255,255,.08);border-radius:999px">
                <div style="height:100%;width:${soc}%;background:linear-gradient(90deg,#ff5252,#ffd600 65%,#00e676);border-radius:999px"></div>
                <div style="position:absolute;top:-3px;bottom:-3px;left:${target}%;width:3px;background:#ff9800;transform:translateX(-50%)"></div>
              </div>
              <b style="font-size:1.2rem">${range} km</b>
            </div>`;
        ]]]
  - type: custom:mushroom-select-card
    entity: input_select.mode_de_charge_ve
    name: Stratégie de charge
  - type: custom:mushroom-number-card
    entity: input_number.limite_de_charge_cible
    name: Cible batterie
```

### Notes

- Mode `queued` : les décisions sont ré-évaluées à chaque changement (tarif, SoC, état, puissance) et toutes les 15 min.
- Un démarrage n'est tenté que sur un **événement nouveau** (changement de tarif ou de mode, branchement, cible modifiée, redémarrage HA), jamais en boucle sur le watchdog. On ne réveille donc pas un chargeur qui refuse de charger.
- Pour le délestage dynamique (Linky 6 kVA, surplus solaire), créez une automatisation dédiée qui agit sur la consigne d'ampérage.
