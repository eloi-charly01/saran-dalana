# Saran-dalana

Base de données ouverte des tarifs, itinéraires et coopératives de transport public à Madagascar.

## Language

**Coopérative**:
Organisation qui exploite des lignes de transport public (par exemple Soatrans, Cotisse).
_Avoid_: Compagnie, société, transporteur

**Lieu**:
Ville ou arrêt qui sert de départ ou de destination à un **Trajet**.
_Avoid_: Localité, station, point

**Trajet**:
Liaison orientée d'un **Lieu** de départ vers un **Lieu** de destination. Tananarive → Antsirabe et Antsirabe → Tananarive sont deux trajets distincts.
_Avoid_: Ligne, itinéraire, route

**Catégorie de véhicule**:
Type de véhicule utilisé pour un **Trajet** (taxi-brousse, bus, etc.).
_Avoid_: Classe, type de transport

**Tarif**:
Prix payé par un voyageur pour un **Trajet** donné, pour une **Coopérative** et une **Catégorie de véhicule**, exprimé dans une devise (l'Ariary, MGA, au départ) et valable à partir d'une date d'effet.
_Avoid_: Prix, coût

**Source**:
Origine documentée d'une information (observation, document, déclaration), obligatoire pour tout **Tarif**.
_Avoid_: Référence, provenance

**Statut de vérification**:
État de fiabilité d'une information : `unverified`, `verified` ou `outdated`.
_Avoid_: Validation, état
