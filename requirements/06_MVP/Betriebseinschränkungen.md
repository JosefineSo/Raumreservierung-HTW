**Betriebseinschränkungen**

aus der ISO-Kategorie 9. Betriebssicherheit (Safety)

**ID:** REQ-SAFE-9.1

**Anforderung:** Die Website muss sicherstellen, dass sensible Systemressourcen und technische Schnittstellen nur innerhalb festgelegter Grenzen genutzt werden können. Dazu gehören beispielsweise Begrenzungen der Anzahl gleichzeitiger Anfragen, der Größe hochgeladener Dateien sowie der maximal zulässigen Datenmengen bei Schnittstellenabfragen.

Werden diese Grenzen überschritten, muss das System die entsprechenden Anfragen kontrolliert ablehnen, ohne dass die Stabilität oder Verfügbarkeit der gesamten Anwendung beeinträchtigt wird.

**Abnahmekriterium:** Bei Überschreitung der festgelegten Grenzwerte werden entsprechende Anfragen abgelehnt. Die Website bleibt weiterhin funktionsfähig und reagiert auf reguläre Anfragen.
