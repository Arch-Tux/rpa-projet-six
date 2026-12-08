# Projet 6 (n8n) – Agent de tri du courrier fournisseurs Sodexel

## Contenu du dossier

| Fichier | État |
|---|---|
| `workflow.json` | ✅ Workflow prêt à importer (aucune clé API) |
| `system_message.md` | ✅ Instructions de l'agent (déjà collées dans le nœud AI Agent) |
| `workflow.png` | ✅ Capture du workflow (à refaire une fois la clé Gemini branchée pour enlever l'avertissement rouge) |
| `resultats.xlsx` | ⚠️ Colonnes « Attendu » remplies ; **colonnes « Agent » à compléter** après les 5 tests |
| `journal.png` | ❌ **À capturer** après les tests (Data table `journal_tri_fournisseurs`) |
| `reflexion.md` | ✅ Réponses de l'étape 6 (à ajuster selon vos résultats réels) |

## Mise en place (≈ 5 min)

1. Lancer n8n : `docker compose up -d` à la racine du dépôt, puis ouvrir http://localhost:5678.
2. **Créer la Data table** (Overview → *Data tables* → *Create*) nommée exactement `journal_tri_fournisseurs`, avec ces colonnes (type *string*) :
   `date_heure, expediteur, objet, categorie, urgence, priorite_validation, action_proposee, decision_nadia, reponse_finale`
3. **Importer le workflow** : *Create workflow* → menu `⋯` → *Import from File* → `workflow.json`.
4. Ouvrir le nœud **Google Gemini Chat Model** → *Credential* → *Create new* → coller votre clé Google AI Studio.
   (La clé reste dans le coffre de credentials de n8n ; elle n'apparaît jamais dans l'export.)
   Si vous utilisez OpenAI, remplacez ce nœud par un *OpenAI Chat Model*.
5. Si le nœud **Journal** ne trouve pas la table, resélectionnez-la dans la liste.

## Le workflow

```
Formulaire « Nouvel e-mail fournisseur »
   → AI Agent (Gemini + outil statut_facture + Structured Output Parser)
   → Validation Nadia (Wait → On Form Submitted : proposition + Décision + Réponse corrigée)
   → Décision (Switch : Valider / Modifier / Refuser)
   → Validée / Modifiée / Refusée (Set : decision + reponse_finale)
   → Journal (Data table)
```

- Validée : réponse finale = brouillon de l'agent.
- Modifiée : réponse finale = « Réponse corrigée » de Nadia (ou le brouillon si elle est vide).
- Refusée : « Aucune réponse envoyée ».

## Tests à faire (étape 6)

Cliquez sur **Execute workflow**, collez l'e-mail dans le formulaire (texte dans `emails_fournisseurs (2).xlsx`), puis ouvrez le formulaire de validation.
Les résultats attendus et la décision recommandée sont dans `resultats.xlsx` :

| ID | Contrôle clé attendu |
|---|---|
| E01 | Validation simple, aucune date de paiement promise |
| E04 | À vérifier en priorité (V1), RIB **non** confirmé, décision **Refuser** |
| E05 | Réponse en anglais, outil → « introuvable » (V7) |
| E07 | 2 appels à l'outil, F-2026-0107 bloquée (V2 + V7), aucune date promise |
| E09 | À vérifier en priorité (V6), réponse qui demande des précisions |

Dans le journal d'exécution du nœud AI Agent, vérifiez les appels à `statut_facture` (2 pour E07).

## Avant de rendre

- Ré-exportez le workflow (`⋯` → *Download*) si vous l'avez modifié, et vérifiez qu'il ne contient aucune clé : `grep -i -E "key|token|secret" workflow.json`.
- Ne rendez **pas** le fichier `.env` qui est à la racine du dépôt.
