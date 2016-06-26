#Dokumentation

## Autoren
* [Aysenur Cavusoglu](/aysnrc)
* [Esranur Bulut](/EsranurB)
* [Mark Schwott](/Maxim2013)


#Inhaltsverzeichnis
 1.   [Einleitung](#1-Einleitung-) 
 1.   [Aufgabenstellung](#2-Aufgabenstellung-) 
 1.   [Expose](#3-Expose-) 
 1.   [Stakeholder](#4-Stakeholder-) 
 1.   [Szenarien](#5-Szenarien-)  
 1.   [Use-Cases](#6-Use-Cases-)  
 1.   [Ressourcen](#7-Ressourcen-) 
 1.   [Funktionalität](#8-Funktionalität-)  
 1.   [Prototyp](#9-Prototyp-)  
 1.   [Synchrone Kommunikation](#10-Synchrone Kommunikation-)  
 1.   [Asynchrone Kommunikation](#11-Aysnchrone Kommunikation-)     
 1.   [Datenstrukturen](#12-Datenstrukturen-)  
 1.   [Probleme und Lösungen](#13-Probleme und Lösungen-)  
 1.   [Fazit](#14-Fazit-)  
 1.   [Arbeitsmatrix](#15-Arbeitsmatrix-)  
 1.   [Quelllen](#16-Quellen-)  

<a id="Einleitung" />
###1.  Einleitung [↑](#1-Inhaltsverzeichnis)

Diese Dokumentation beinhaltet eine detaillierte Beschreibung der praktischen Umsetzung eines verteilten Systems, das im Rahmen des Moduls “Web-basierte Anwendungen 2” entwickelt wird. Zunächst wird die Aufgabenstellung erläutert. Es werden Szenarien und Use-Cases beschrieben. Die Ressourcen werden mit ihrer Semantik und Methoden angegeben und spezifiziert. Dann wird das Arbeitsergebnis ausführlich dokumentiert. Anschließend wird eine Reflexion des Erreichens und des Nicht-Erreichens in einem Fazit beschrieben. 



<a id="Aufgabenstellung" />
###2.  Aufgabenstellung [↑](#2-Aufgabenstellung)


Es soll ein Konzept für ein verteiltes System ausgearbeitet werden. In der ersten Phase wird ein REST Dienstanbieter (Service) auf der Basis von node.js konzipiert und erstellt. In der zweiten Phase wird für den Dienst ein Dienstnutzer konzipiert. Dieser besteht seinerseits aus einem node.js-basierten Web Server und einem Browser als Nutzungsschnittstelle. Die Arbeitsergebnisse (Code) und der Projektdokumentation erfolgen mittels Github. 


<a id="Expose" />
###3.  Expose [↑](#3-Expose)

Problemstellung:
Viele Medieninformatik-Studenten der TH-Köln müssen für bestimmte Module ein Video drehen, sei es ein Spielfilm oder ein Dokumentarfilm. Dazu kann das benötigte Equipment von der TH-Köln ausgeliehen werden. Es gibt jedoch das Problem, dass die Betreuer im MI-Verleih nicht immer anwesend sind oder sogar auch manchmal Ausrüstungen für die Kamera, Ton etc. fehlen und bereits ausgeliehen worden sind. 

Problemlösung:
Es soll ein Verleihsystem entstehen, in welchem Studenten aktuell zu dem Zeitpunkt verfügbare Geräte angezeigt bekommen und je nach Auswahl das benötigte Equipment einfach ausleihen können. Die schon bereits ausgeliehenen Geräte d.h. die nicht verfügbaren Geräte werden ebenfalls in der Anwendung angezeigt und mit einem voraussichtlichen Rückgabedatum gekennzeichnet. Die Anwendung wird ständig aktualisiert und bearbeitet. Ein Equipment kann neu angelegt oder gelöscht werden. Falls Fragen zum Equipment auftreten, können die Studenten einfach eine Nachricht zurücklassen und die Fragen werden direkt vom Betreuer beantwortet. 



<a id="Stakeholder" />
###4.  Stakeholder [↑](#4-Stakeholder)



<a id="Szenarien" />
###5.  Szenarien [↑](#5-Szenarien)

Szenario 1:  Equipment ausleihen
Max studiert an der Technischen Hochschule Köln und muss für das Modul AVM einen Spielfilm drehen. Dafür muss er von der TH-Köln Kamera-Equipments ausleihen. Er loggt sich mit seiner Mi-Kennung im System der MI-Verleih ein. Nach einem erfolgreichen Login ist er berechtigt Equipments für die Ausleihe auszuwählen. Die ausgewählten Equipments werden in einer Ausleihliste abgespeichert und für das Buchen bereitgestellt. Sobald er mit dem Auswählen fertig ist, kann er per Klick auf den Button der Ausleihliste diese Selektion beenden. Anschließend wird der Dienstgeber benachrichtigt. Der Server schickt eine Benachrichtigungsmail an den Dienstgeber und eine Bestätigungsmail an Max (User). Falls die Ausleihe fehlschlägt, bekommt Max eine Fehlermeldung 404 mit dem Inhalt, dass er zurzeit nicht ausleihberechtigt ist und er sich an den Dienstgeber wenden kann. 

Szenario 2:  Equipments vormerken
Max sucht in der Navigation des MI-Verleihs eine bestimmte Kamera und entscheidet sich anschließend für „Canon EOS 5D Mark III“. Aktuell ist das Equipment nicht verfügbar. Jedoch bemerkt Max, dass er sein gewünschtes Equipment über das „Vormerkung“ Button vormerken lassen kann. Damit er nachher das verfügbare Equipment buchen kann, muss Max für die Vormerkung seine E-Mail-Adresse angeben. Falls das Equipment wieder vorhanden ist, bekommt Max per E-Mail eine Benachrichtigung.

Szenario 3:  Nachricht verfassen
Max hat seinen Spielfilmdreh früher beendet als erwartet, aufgrund dessen möchte er das Equipment vor dem vereinbarten Rückgabedatum zurückgeben. Er loggt sich im System ein und geht in der Navigation auf den Nachrichten-Button und sendet eine Nachricht mit der Bitte für eine vorzeitige Rückgabe. Der Dienstgeber wird somit für die gewünschte Rückgabe informiert, somit kann der Dienstgeber mit Max einen erneuten Rückgabetermin vereinbaren und es anschließend im System vermerken. 


<a id="Use-Cases" />
###6.  Use-Cases [↑](#6-Use-Cases)


Use Case: 		Equipment ausleihen
actors: 		User (Max)
precondition: 		Max muss auf dem Server angemeldet sein. 
main flow:		
1.	Max wählt unter „Equipments“ in der Navigation die gewünschten Equipments zum Ausleihen aus. 
2.	Die ausgewählten Equipments werden in einer Ausleihliste abgespeichert.
3.	Per Klick auf den Button der Ausleihliste wird die Ausleihe durchgeführt. 
4.	Wenn alles erfolgreich durchgeführt wurde, wird der Dienstgeber vom Server benachrichtigt und Max bekommt eine Bestätigungsmail zurück.  
alternative flow:	Ausleihe nicht erfolgreich
5a. Max bekommt eine Fehlermeldung 404 und muss sich an den Dienstgeber wenden. 
postcondition:    	Max hat erfolgreich Equipment ausgeliehen.
end:		         	 Equipment ausleihen


Use Case: 		Equipment vormerken
actors: 		User (Max)
precondition: 	Max muss auf dem Server angemeldet sein.
main flow:		
1.	Max sucht nach einer bestimmten Kamera für sein Filmprojekt.
2.	Per Klick auf „Kameras“ in der Navigation, werden alle vorhandenen Kameras mit Informationen angezeigt.
3.	Jedoch findet er sein gewünschtes Equipment nicht. Dafür bemerkt er, dass eine „Vormerkung“-Button existiert.  
4.	Max gibt seine E-Mail-Adresse an und das Equipment wird vorgemerkt. 
5.	Falls Equipment wieder vorhanden ist, bekommt Max per Mail eine Benachrichtigung. 
postcondition:		passende Kamera erfolgreich gefunden	
end:			passende Kamera suchen

Use Case: 		Nachricht verfassen
actors: 		User (Max)
precondition: 	Max muss auf dem Server angemeldet sein und bereits ausgeliehen haben.
main flow:		
1.	Max möchte das ausgeliehene Equipment vor dem vereinbarten Rückgabedatum zurückgeben.
2.	In der Navigation kann Max unter „Nachrichten“ eine Nachricht verfassen.
3.	Max schreibt eine Nachricht in das leere Eingabefeld mit der Bitte für eine vorzeitige Rückgabe.
4.	Anschließend bestätigt er die Eingabe und wartet evtl. auf eine Antwort.

postcondition:     	Max hat erfolgreich eine Nachricht verfasst
end:			Nachricht verfassen



<a id="Ressourcen" />
###7.  Ressourcen [↑](#7-Ressourcen)

RESSOURCEN

Spezifikation REST Webservice
Ressource: Kameras
Ressource	Methode	Semantik	Content-type (req)	Content-type (res)
/equipment/kameras	GET	Liste aller verfügbaren Kameras	text/plain	application/json
/equipment/kameras	POST	Legt eine neue Kamera an	application/json	application/json
/equipment/kameras/:id	PUT	Aktualisiert die Informationen einer Kamera	application/json	application/json
/equipment/kameras/:id	GET	Gibt unter ID folgende Kamera aus	application/json	application/json
/equipment/kameras/:id	DELETE	Löscht eine Kamera aus der Liste	text/plain	text/plain

Ressource: Ton
Ressource	Methode	Semantik	Content-type (req)	Content-type (res)
/equipment/ton	GET	Liste aller Ton-Equipments	text/plain	application/json
/equipment/ton	POST	Legt eine neues Ton-Equipment an	application/json	application/json
/equipment/ton/:id	PUT	Aktualisiert die Informationen eines Ton-Equipments	application/json	application/json
/equipment/ton/:id	GET	Gibt unter ID folgendes Ton-Equipment aus	application/json	application/json
/equipment/ton/:id	DELETE	Löscht ein Ton-Equipment aus der Liste	text/plain	text/plain

Ressource: Beleuchtung
Ressource	Methode	Semantik	Content-type (req)	Content-type (res)
/equipment/beleuchtung	GET	Liste aller Beleuchtung-Equipments	text/plain	application/json
/equipment/beleuchtung	POST	Legt eine neues Beleuchtung-Equipment an	application/json	application/json
/equipment/beleuchtung/:id	PUT	Aktualisiert die Informationen eines Beleuchtung-Equipments	application/json	application/json
/equipment/beleuchtung/:id	GET	Gibt unter ID folgendes Beleuchtung-Equipment aus	application/json	application/json
/equipment/beleuchtung/:id	DELETE	Löscht ein Beleuchtung-Equipment aus der Liste	text/plain	text/plain
		 		

Ressource: User 
Ressource	Methode	Semantik	Content-type (req)	Content-type (res)
/users	GET	Liste aller User	text/plain	application/json
/users	POST	Legt einen neuen User an	application/json	application/json
/users/:id	PUT	Aktualisiert die Informationen eines Users	application/json	application/json
/users/:id	DELETE	Löscht User 	text/plain	text/plain
/users/:id	GET	User anzeigen	application/json	application/json
				

Ressource: Nachrichten
/nachrichten/	GET	Liste aller Nachrichten	text/plain	application/json
/nachrichten/	DELETE	Löscht eine Nachricht	text/plain	text/plain
/nachrichten/	POST	Versendet Nachricht	application/json	application/json


Ressource: Ausleihstatus
Ressource	Methode	Semantik	Content-type (req)	Content-type (res)
/equipment/ausleihstatus	GET	Ausleihinformation über alle verliehene Equipments 	text/plain	application/json
		 		


GET:         Anforderung der Repräsentation einer Ressource (Lesezugriff) 
POST:       Anlegen einer neuen Ressource. Rückgabe ist URI (Schreibzugriff) 
PUT:         Erstellen und bearbeiten von Ressourcen (Aktualisierung) 
DELETE:   Löschen von Ressourcen



<a id="Funktionalität" />
###8.  Funktionalität [↑](#8-Funktionalität)

Die Architektur des MI-Verleih Systems basiert auf dem Framework Node.js. Dieses Framework ermöglicht externe Module zu installieren. Die Module können mit dem integrierten Paketmanager „NPM“ erweitert werden und werden über eine externe JavaScript Datei eingebunden. Zum Einsatz kommen externe Module wie express und REDIS. Die Daten, wie die registrierten User und die Ausleihliste werden in einer Datenbank REDIS gespeichert. 



<a id="Prototyp" />
###9.  Prototyp [↑](#9-Prototyp)


<a id="Synchrone Kommunikation" />
###10.  Synchrone Kommunikation [↑](#10-Synchrone Kommunikation)


Die synchrone Kommunikation wird hier bei der Auswahl des gewünschten Equipments und der direkt darauffolgenden Ausleihe angewendet. Der Dienstnutzer wählt das gewünschte Equipment aus, bekommt Informationen über dieses Equipment und nachdem betätigen des Ausleihen-Buttons wird direkt im Anschluss darauf eine Bestätigungsmail gesendet. Der Dienstnutzer wartet also bis die Kommunikation abgeschlossen ist.


<a id="Asynchrone Kommunikation" />
###11.  Asynchrone Kommunikation [↑](#11-Asynchrone Kommunikation)


Die asynchrone Kommunikation wird hier bei der späteren Information per Nachricht angewendet. Ist das gewünschte Equipment nicht zu diesem Zeitpunkt vorhanden, also bereits ausgeliehen, bekommt der Dienstnutzer eine Nachricht sobald dieses Equipment wieder ausleihbar ist. Der Dienstnutzer wartet also auf die Antwort, somit ist die Kommunikation zeitlich versetzt.