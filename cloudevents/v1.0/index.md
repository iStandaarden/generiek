Schema's

Voor notificeren en melden in het Netwerkmodel zijn vier JSON-schema's gedefinieerd: één schema voor het volledige CloudEvent (de envelop), één met gedeelde definities en twee dataschema's waarnaar het attribuut `dataschema` verwijst.

| Bestand | Wat het doet |
|---|---|
| [`cloudevents.schema.json`](https://istandaarden.github.io/generiek/cloudevents/v1.0/cloudevents.schema.json) | Het schema voor de envelop, het volledige CloudEvent. Daarin staan alle attributen en de extensies `istdreceiver` en `istdsubscription`. Aan het `type` ziet het schema of het om een melding of een notificatie gaat, en kiest dan het juiste schema voor `data` en de juiste regels voor `source`. Andere attributen zijn niet toegestaan. |
| [`common.schema.json`](https://istandaarden.github.io/generiek/cloudevents/v1.0/common.schema.json) | De gedeelde definities: UUID, de URN van een organisatie, de opbouw van `source` en `type`, een verwijzing naar een record en een foutcode. Hier staat ook de toelichting dat de `id` random is, zoals het NL GOV-profiel vraagt. |
| [`notificatie.schema.json`](https://istandaarden.github.io/generiek/cloudevents/v1.0/notificatie.schema.json) | De inhoud van `data` bij een notificatie: alleen `subjectList`, met verwijzingen naar records. |
| [`melding.schema.json`](https://istandaarden.github.io/generiek/cloudevents/v1.0/melding.schema.json) | De inhoud van `data` bij een melding: `subjectList` met foutcodes, en optioneel `melder`. |

De schema's worden gepubliceerd in een versiemap (`v1.0`). Een gepubliceerde versiemap wordt niet meer gewijzigd. Een niet-compatibele wijziging krijgt een nieuwe versiemap en daarmee een nieuwe URI.

Niet alle regels zijn in een schema te controleren. Dat het register in `source` bij een notificatie gelijk is aan het register in `type`, en dat `source` en `istdreceiver` passen bij de identiteit uit het access token, wordt door de PEP gecontroleerd.
