# Example:
```kotlin
import net.darkdevelopers.darkbedrock.darkness.spigot.team.TeamListener
import net.darkdevelopers.darkbedrock.darkness.spigot.team.generateTeams

TeamListener(JAVAPLUGIN, generateTeams(teamsCount = 2))
```
Der "TeamListener" registriert sich automatisch selber, dafür wird das JavaPlugin benötigt.

Der Parameter "teamsCount" gibt die Anzahl der generierten Teams an.

Mit dem Parameter "colored" kann man angeben, ob, die bis zu 14, Farben für die Team Namen verwendet werden sollen oder einfach T(N). Der Standard Wert ist "true". Falls es mehr als 14 Teams sind wird immer uncolored Teams verwendet.