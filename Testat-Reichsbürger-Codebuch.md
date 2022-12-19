<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>


CODEBUCH - Reichsbürger-Netzwerk |  
-- | --
  |  
**Wert**| **Kommentar**
  |  
**edgelist**
-- | --
**from**| definiert den Sender einer Beziehung im gerichteten Netzwerk. Entspricht ID in der Nodelist. Keine Sonderzeichen, nur ein Kürzel.
**to**| definiert den Empfänger in ungerichteten Netzwerken. Entspricht ID in der Nodelist. Keine Sonderzeichen, nur ein Kürzel.
**relation** | Verhältnis bzw. Beziehung zwischen Personen oder Organisationen.
_Anführer_ | Chefrolle in der Organisation
_Mit-Anführer_ | Hohe Rolle in der Organisation
_Kollegen_ | Zusammenarbeit in Organisation
_Mitgründer_ | Mitbegründer einer Organisation
_Angestellter_ | Beziehung in Angestellten- bzw. anstellungsähnlichem Verhältnis
_Partner_| Liebesbeziehung
_Ex-Partner_ | ehemalige Liebesbeziehung
  |  
  |  
**nodelist**| Grundregel: die IDs der Nodelist müssen mit den IDs der Edgelist komplett übereinstimmen. Ausprägungen der Attribute in der Regel numerisch definieren.
-- | --
**id**| eindeutige Identifikation jedes einzelnen Knotens (vertex), der erfasst wird.
**name**| Name oder Bezeichnung des Knotens.
**type**| definiert ob der jeweilige Knoten eine Person oder Organisation ist.
**sector**| definiert das gesellschaftliche Teilsystem wozu der Beruf bzw. die Organisation zuzuordnen ist.
**NA**| definiert fehlende Werte, bei der Datenerhebung das Feld einfach leer lassen, R rechnet NAs (missing values) automatisch raus.
  |  


